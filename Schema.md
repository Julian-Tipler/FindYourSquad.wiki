# MongoDB Database Schema

## `users`
```js
const UserSchema = new Schema({
  username: { type: String, required: true },
  email: { type: String, required: true },
  password: { type: String, required: true },
  platform: { type: String, required: true },
  communityRating: { type: Float, required: false },
  bio: { type: Text, required: true },
}, {
  timestamps: true
})
```
## `games`
```js
const GameSchema = new Schema({
  title: { type: String, required: true },
  description: { type: String, required: true },
  characters: { array: Array, required: true },
  squadSize: { array: Array, required: true },
}, {
  timestamps: true
})
```
## `stats`
```js
const StatSchema = new Schema({
  user_id: { type: Schema.Types.objectId, ref: users, required: true },
  game: { type: Schema.Types.objectId, ref: games, required: true },
  stats: { type: Object, required: true }
}, {
  timestamps: true
})
```
## `groups`
```js
const GroupSchema = new Schema({
  name: { type: String, required: true },
  game: { type: Schema.Types.objectId, ref: games, required: true },
  generalBio: { type: Text, required: true },
}, {
  timestamps: true
})
```
## `group-users`
```js
const GroupPlayerSchema = new Schema({
  group: { type: Schema.Types.ObjectId, ref: 'groups' },
  user: { type: Schema.Types.ObjectId, ref: 'users' },
}, {
  timestamps: true
})
```
## `messages`
```js
const MessageSchema = new Schema({
    group: {
        type: Schema.Types.ObjectId,
        ref: 'conversations',
    },
    to: {
        type: Schema.Types.ObjectId,
        ref: 'users',
    },
    from: {
        type: Schema.Types.ObjectId,
        ref: 'users',
    },
    body: {
        type: String,
        required: true,
    },
    date: {
        type: String,
        default: Date.now,
    },
});
```js