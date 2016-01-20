
### !Followers _[Channel]_

Gets the total amount of followers for an account.

#### Parameters

| Name | Permission | Required | Type |
|------|------------|----------|------|
| Channel | Moderator | No | String |

##### Examples

Checking this channel:
> **!followers**
>> `Alca` has 161 followers.

Checking another channel with a goal set:
> **!followers** `thanks4thedome`
>> `Thanks4TheDome` has 17,348 followers. 2,652 to go until 20,000 followers!

### !LastFollowers _[Channel]_

Gets the last 10 followers for an account.

#### Parameters

| Name | Permission | Required | Type |
|------|------------|----------|------|
| Channel | Moderator | No | String |

##### Examples

Checking this channel:
> **!followers**
>> `Alca's` last 10 followers: squilibob, KlumaAK1, ..., Califo, Premiumdazed_.

Checking another channel:
> **!followers** `thanks4thedome`
>> `Thanks4TheDome's` last 10 followers: Cwazy_3la2oo, robby345, ..., JabbyBoyy, cryptochroma.

### !Following _[Username]_ _[Channel]_ [[https://raw.githubusercontent.com/AlcaDesign/AlcabotSite/gh-pages/images/sub-black.png|alt=Subscribe]]

Check if someone is following a channel.

#### Parameters

| Name | Permission | Required | Type |
|------|------------|----------|------|
| Username | Moderator | No | String |
| Channel | Moderator | No | String |

##### Examples

Checking self in this channel:
> **!following**
>> `Alca`, you followed 1y 122d 12h 13m 52s ago.

Checking another person:
> **!following** `thanks4thedome`
>> `Thanks4TheDome` is not following.

Checking self in another channel:
> **!following** `me` `johnnyvito`
>> `Alca`, you followed `JohnnyVITO` 318d 15h 0m 35s ago..

Checking another person in another channel:
> **!following** `johnnyvito` `thanks4thedome`
>> `JohnnyVITO` followed `Thanks4TheDome` 1y 226d 17h 24m 30s ago.