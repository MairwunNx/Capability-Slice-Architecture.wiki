# Projections

A slice keeps what the data means. A projection turns that meaning into what the UI shows. This page explains why CSA splits the two and where the projection lives.

## The slice keeps meaning

A like keeps a number and a flag:

```kotlin
data class LikeSlice(val liked: Boolean = false, val likes: Int = 0)
```

It never keeps “1.2K”, a colour, or a string resource. Text depends on the locale, the screen size, and the design of the week. Meaning depends on the product. Keeping them apart lets you change one without the other.

## The projection makes the text

A projection is a pure function from one or more slices to a UI model:

```kotlin
data class LikeUi(val label: String, val icon: Icon, val tint: Tint)

fun LikeSlice.toUi(compact: (Int) -> String) = LikeUi(
    label = compact(likes),
    icon = if (liked) Icon.HeartFilled else Icon.Heart,
    tint = if (liked) Tint.Accent else Tint.Muted,
)
```

Formatters, such as `compact`, arrive as parameters. So a projection tests as a plain function, often as a table of inputs and outputs, without DI and without a device.

## Joining slices

The UI often needs two slices at once: a post shows its like and the number of comments. A capability can’t read a neighbour’s slice ([rule 3](Five-rules#3-the-runtime-is-the-only-bus)), but a projection can join any slices it likes:

```kotlin
fun postUi(like: LikeSlice, comments: CommentsSlice, compact: (Int) -> String) = PostUi(
    like = like.toUi(compact),
    comments = compact(comments.total),
    canReply = comments.open,
)
```

The capabilities stay independent, and the join gets its own test. Keep each projection to a handful of sources. For more, build an intermediate projection first.

## Rules for a projection

- **Pure.** No I/O, no clock, no DI. What it needs arrives as a parameter.
- **Total.** It must not fail on the initial slice, an empty list, a loading state, or a missing value. The host computes the first UI model at once, before any data arrives.
- **Only for the UI.** A field the UI alone needs belongs in the projection, not in the slice.
- **No decisions.** A condition that means something for the product, such as who may reply, belongs in a capability. The projection only shows what the slice already decided.
- **Lives with the host,** in the presentation layer. The capability never knows its projection.
