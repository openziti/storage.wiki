# Motivation
## Context Threading

### Raft Index
The primary goal for v0.2 was to be able to thread the raft index whatever raft command is executing through a bbolt transaction, so that we can store the current raft index in the DB. This will let us know what state we're in at start and will let us skip applying commands that we've already applied. If we can do that, we don't have to start with a blank DB every time. If we can do that, the we can apply DB updates at startup, as we've always done in the past, instead of trying to figure out where we were in the raft command stream.

If we're trying to thread some context through the raft transaction, we might as well try to solve some other problems while we're at it.

### Change Attribution
We need to generate entity change events and as part of that we want to be able to attribute changes to their authors. To do that we need to inject some state into the transaction. Ideally we could use the same mechanism that we use for the raft index. 

### Aggregate Commands
There's been some discussion of adding some form of manifest, where you could post a set of commands or target state. If we can update the API now to where we could facilitate that, we should consider it.

## Opportunistic Updates

### Generics
The store API was written pre-generics. If we can make the API safer or more expressive using generics, let's do so. Specifically we should be able to find/load/list typed entities instead of using `bbolt.Entity`. The listener API, which uses a third party non-generic library is also a good candidate for generics. This would simplify the consumer APIs quite a bit.

### General API tidying
If we can remove unused bits or reorganize things to make them clearer or simpler, let's do so.

# Implementation

## Context Threading
The v0.1 API for update transactions looks like:

```golang
type Db interface {
	Update(fn func(tx *bbolt.Tx) error) error
        ...
}
```

which matches the `bbolt.Db` interface. The create/update/delete operations on store do take a `MutateContext`, which looks like:

```golang
type MutateContext interface {
	Tx() *bbolt.Tx
	AddEvent(em events.EventEmmiter, name events.EventName, entity Entity)
	IsSystemContext() bool
	GetSystemContext() MutateContext
}
```

This has some state, in that you can register events to be fired on transaction commit. However, other state cannot be passed through. To achieve our goals, then, these two APIs were updated.

```golang
type MutateContext interface {
	Tx() *bbolt.Tx
	AddPreCommitAction(func(ctx MutateContext) error)
	RunPreCommitActions() error
	AddCommitAction(func())
	setTx(tx *bbolt.Tx) MutateContext
	IsSystemContext() bool
	GetSystemContext() MutateContext
	Context() context.Context
	UpdateContext(func(ctx context.Context) context.Context) MutateContext
}
```

The `MutateContext` now contains a `context.Context`, which allows us to pass through arbitrary state. The `fabric` and `edge` projects care about the specifics of the state, but in `storage` we just want some mechanism to store the state and aren't going to dictate the format of it. We've also generalized the eventing so you can add a pre-commit or post-commit action, which could be event related or not. 

**NOTE**: Replacing `MutateContext` with `context.Context` was considered, but would have been very unergonomic. `context.Context` is entirely untyped so every time we wanted to grab the `Tx` we would have call some helper function to do it. Every use of the context would have involved casting and helper functions. Here we've go the context, and if need be we could turn things inside-out and store the `MutateContext` inside the `context.Context` if we needed to pass through to some context oriented function.  

The `Update` method has been changed to take a `MutateContext` as does the func called inside the transaction.

```golang
type Db interface {
	Update(ctx MutateContext, fn func(ctx MutateContext) error) error
        ...
}
```

This allows us to pass state into the transaction inside a `MutateContext`. The Update method is also smart and won't start an update transaction if we're already inside of one. This will let us call multiple commands in the same transaction, without having to change the APIs.

## `change.Context`
The storage library doesn't care about the data being threaded through. That will be managed by the fabric and edge components. Rather than storing each piece of data independently in the `context.Context` we're going to use a data structure to store things together.

```golang
type Context struct {
	Attributes map[string]string
	RaftIndex  uint64
}
```

We have some utility methods to make using a change context more ergnomic. Here is how a change context is created for edge REST requests.

```golang
func (rc *RequestContext) NewChangeContext() *change.Context {
	src := fmt.Sprintf("rest[auth=edge/host=%v/method=%v/remote=%v]", rc.GetRequest().Host, rc.GetRequest().Method, rc.GetRequest().RemoteAddr)
	changeCtx := change.New().SetSource(src)

	if rc.Identity != nil {
		changeCtx.SetChangeAuthorId(rc.Identity.Id).SetChangeAuthorName(rc.Identity.Name)
	}

	if rc.Request.Form.Has("traceId") {
		changeCtx.SetTraceId(rc.Request.Form.Get("traceId"))
	}
	return changeCtx
}
```

We also have some ways to easily move to and from `context.Context` or `MutateContext`. We also need to be able to thread contexts through raft commands. This is why there are methods to translate `*change.Context` instances to and from protobuf.

```golang

func (self *Context) GetContext() context.Context { ... }
func (self *Context) NewMutateContext() boltz.MutateContext { ... }
func (self *Context) AddToContext(ctx context.Context) context.Context { ... }
func (self *Context) ToProtoBuf() *cmd_pb.ChangeContext { ... }

func FromContext(ctx context.Context) *Context { ... }
func FromProtoBuf(ctx *cmd_pb.ChangeContext) *Context { ... }
```

## Generics/Store API Changes
In 0.1 we had `ListStore` and `CrudStore`. `ListStore` was focused on store configuration and querying operations while `CrudStore` extended `ListStore` with CRUD operations. 

This separation was a function of how the library developed and wasn't a useful distinction. In 0.2 we have the following 