You need a resque working for developing with processed videos. However, starting the default number of resque workers (3) fails. You can start one resque worker only with:

```sh
rake workers:start COUNT=1
```