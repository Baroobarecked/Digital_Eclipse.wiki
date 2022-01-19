# Database Schema

![db schema image](https://bl3302files.storage.live.com/y4muZbsKDfUi_DHah6YQPVtIgUJRN8xlOYCUWOFUpPIE9uC1cxwu7FncpF3P4A805sWl9g4IXBYi28DTABNbqcKfHo5cgrAGLl28ojGlesfvCB0OC4DU9gjj_DRzEeEBGbymMxfoxHj5Mrsbn2e4PGE-nikp8cKpgRHwBjBD8oXL2jT8rccex0nYgucd3tFAfGO?width=921&height=804&cropmode=none)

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


