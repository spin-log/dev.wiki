- via: [`dev-propose`](https://github.com/spin-log/dev-propose/wiki/French-AN-text-process/)

- only the votes seem to have been updated with data for 2018 (no _séances/questions publiques_)
  - `spin`⠶`m`⠶`comp`⠶`cyl`⠶`poll`⠶`fr`⠶`an`⠶`votes`

```sh
cat Scrutins_XIV.xml | tr '<' '\n' | grep 'date' | grep 2018 | sort | uniq | cut -d\> -f 2
```

```
2018-01-18
2018-01-18
2018-01-22
2018-01-23
2018-01-24
2018-01-25
2018-01-25
2018-01-30
2018-01-30
2018-01-30
2018-01-30
2018-01-30
2018-01-30
2018-01-30
2018-01-30
2018-01-30
2018-01-30
2018-01-30
2018-01-30
2018-01-31
2018-01-31
2018-02-01
2018-02-01
2018-02-01
2018-02-01
2018-02-01
2018-02-06
2018-02-07
2018-02-07
```