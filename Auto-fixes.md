##clbin  
[sans-whitespace.diff](https://clbin.com/8IeWl) [with-whitespace.diff](https://clbin.com/GGvrP)

##coala-ci-patches branch  
[sans-whitespace.diff](https://github.com/Ryanz12/really-simple-color-picker/blob/coala-ci-patches/sans-whitespace.diff) [with-whitespace.diff](https://github.com/Ryanz12/really-simple-color-picker/blob/coala-ci-patches/with-whitespace.diff)

Some problems were not autofixed, with error  
`Selected default action 'ShowPatchAction' for bear 'CSSLintBear'/'InvalidLinkBear'/'LineLengthBear'/'HTMLLintBear'/'JSHintBear' is not applicable. Action not applied`  
I'm not sure why, so in the meantime I'll leave it there.

For autofixed problem, there is filename which were renamed to follow snake naming-convention. JSON is fixed by sorting keys and following indentation. There is also many links that points to 404 pages, so that gets autofixed too. Then, for css errors, there are rules that's not ordered alphabetically, selectors that are overqualified, `!important` usages, then markdowns are fixed to "comply to the set style". Lastly, lines that are longer than allowed.