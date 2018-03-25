## Available parameter values
See available parameters for each type of parameter by calling the following commands: 

* [getSeasons](getSeasons)
* [getRegions](getRegions)
* [getModes](getModes)
* [getSquadSizes](getSquadSizes)


## Type of parameters
**required** -- `<parameter>`

**optional** -- `[parameter]`

**select one** -- `(option1 | option2 | option3)`

**required select one** -- `<(option1 | option2 | option3)>`

**optional select one** -- `[(option1 | option2 | option3)]`

## Parameter Example ##
`pubg-rank <pubg username> [season=(2018-01 | 2018-02 | 2018-03)] [region=(na | as | kr/jp | kakao | sa | eu | oc | sea)] [mode=(fpp | tpp)]`

`pubg-rank` **requires** a `<pubg username>` parameter and takes the following **optional parameters**: `season=`, `region=` and `mode=`. 

Each of these optional parameters requires that one of the items within the `()` to be selected. Some valid call of this command is:

    `pubg-rank johndoe`

    `pubg-rank johndoe season=2018-03 region=as mode=tpp`

    `pubg-rank janedoe season=2018-03 mode=tpp`

    `pubg-rank johndoe region=eu mode=fpp`

    `...`