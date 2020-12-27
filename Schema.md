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
## `game-categories`
```js
const GameCategorySchema = new Schema({
  title: { type: String, required: true },
  description: { type: String, required: true },
  characters: { array: Array, required: true },
  squadSize: { array: Array, required: true },
}, {
  timestamps: true
})
```
## `apex-player-stats`
```js
const ApexPlayerStatSchema = new Schema({
  player: { type: Schema.Types.ObjectId, ref: 'users' },
  intensity: { type: String, required: true },
  level: { type: Integer, required: true },
  wins: { type: Integer, required: true },
  loss: { type: Integer, required: true },
  winLossRatio: { type: Float, required: true },
  killDeathRatio: { type: Float, required: true },
  main: { type: String, required: true },
  secondary: { type: String, required: true },
}, {
  timestamps: true
})
```
## `amongUs-player-stats`
```js
const AmongUsPlayerStatSchema = new Schema({
  player: { type: Schema.Types.ObjectId, ref: 'users' },
  intensity: { type: String, required: true },
  level: { type: Integer, required: true },
  wins: { type: Integer, required: true },
  loss: { type: Integer, required: true },
  winLossRatio: { type: Float, required: true },
}, {
  timestamps: true
})
```
## `groups`
```js
const GroupSchema = new Schema({
  gameCategory: { type: String, required: true },
  title: { type: String, required: true },
  : { type: String, required: true },
  password: { type: String, required: true },
  platform: { type: String, required: true },
  communityRating: { type: Float, required: false },
  generalBio: { type: Text, required: true },
}, {
  timestamps: true
})
```
## `posts`
```js
const PostSchema = new Schema({
  title: { type: String, required: true },
  : { type: String, required: true },
  password: { type: String, required: true },
  platform: { type: String, required: true },
  communityRating: { type: Float, required: false },
  generalBio: { type: Text, required: true },
}, {
  timestamps: true
})
```