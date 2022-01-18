# Database Schema

![db schema image](https://bl3302files.storage.live.com/y4ms8QwRPSF1pQsu65Ky34dbA2G4W7-udDNLYy_ZO6qIG0JWPN575Vtrw79CVs79MNoNk7rNbEXljzrEJmOPBtFLN2Xzirw0CqUvh-Ii4gMGTAzYfLu0m9Qo8rRnMTllgZyHYRokHcpAB2G8XbfUypV6AoqLWQ7JfaeOnjmvYLyw0_mrYTobDY9qsnZbx5O6ocS?width=1014&height=843&cropmode=none)

## `users`
|column name    |data type    |details    |
|--- |--- |--- |
|id    |integer     |primary key, not null    |
|first_name    |string    |not null    |
|last_name    |string    |not null    |
|username    |string    |not null    |
|email    |string    |not null    |
|password    |hashedpassword    |not null    |
|profile_image    |string    |not null    |

## `albums`
|column name    |data type    |details    |
|--- |--- |--- |
|id    |integer     |primary key, not null    |
|user_id    |integer    |not null    |
|album_title    |string    |not null    |
|album_cover    |string    |not null    |
|release_date    |datetime    |not null    |

## `songs`
|column name    |data type    |details    |
|--- |--- |--- |
|id    |integer     |primary key, not null    |
|record_id    |integer     |not null    |
|songs    |string    |not null    |
|side    |integer    |not null    |

## `forums`
|column name    |data type    |details    |
|--- |--- |--- |
|id    |integer     |primary key, not null    |
|forum_title    |string    |not null, unique    |
|admin    |integer    |not null    |

## `posts`
|column name    |data type    |details    |
|--- |--- |--- |
|id    |integer     |primary key, not null    |
|forum_id    |integer    |not null    |
|user_id    |integer    |not null    |
|content    |string    |not null    |


