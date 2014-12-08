*(An `@` in front of a parameter name indicates that the argument is passed to the function as a token stream that is interpreted once for every `[arg]` call. No `@` means that the argument is interpreted to a string before being passed.)*

|Name|Syntax|
|:--:|-----------|
|[[after]]|`[after: @pattern]`|
|[[alt]]|`[alt: @primary; @secondary]`|
|[[any]]|`[any: @primary; @secondary]`|
|[[arg]]|`[arg: arg-name]`|
|[[before]]|`[before: @pattern]`|
|[[branch]]|`[branch: seed]` or `[branch: seed; @scope]`|
|[[break]]|`[break]`|
|[[capsinfer]]|`[capsinfer: infer-text]`|
|[[case]]|`[case: mode]`|
|[[chance]]|`[chance: percent]`|
|[[char]]|`[char: ranges]`|
|[[close]]|`[close: channel-name]`|
|[[clrt]]|`[clrt: target-name]`|
|[[cmp]]|`[cmp: value-a; value-b; @body]`|
|[[define]]|`[define: flag]`|
|[[dist]]|`[dist: marker-a; marker-b]`|
|[[else]]|`[else: @pattern]`|
|[[even]]|`[even: @pattern]`|
|[[extern]]|`[extern: hook-name; ...]`|
|[[first]]|`[first: @pattern]`|
|[[g]]|`[g]` or `[g: new-generation]`|
|[[get]]|`[get: target-name]`|
|[[group]]|`[group: regex-group]`|
|[[ifdef]]|`[ifdef: flag; @pattern]`|
|[[ifndef]]|`[ifndef: flag; @pattern]`|
|[[is]]|`[is: conditions; @body]`|
|[[last]]|`[last: @pattern]`|
|[[len]]|`[len: string]`|
|[[merge]]|`[merge]`|
|[[middle]]|`[middle: @pattern]`|
|[[notfirst]]|`[notfirst: @pattern]`|
|[[notlast]]|`[notlast: @pattern]`|
|[[notmiddle]]|`[notmiddle: @pattern]`|
|[[nth]]|`[nth: interval; offset; @pattern]`|
|[[num]]|`[num: min; max]`|
|[[numfmt]]|`[numfmt: format-name]`|
|[[mark]]|`[mark: marker-name]`|
|[[match]]|`[match]`|
|[[odd]]|`[odd: @pattern]`|
|[[osend]]|`[osend: target-name; content]`|
|[[out]]|`[out: channel-name; channel-visibility]`|
|[[rep]]|`[rep: repetitions]`|
|[[repcount]]|`[repcount]`|
|[[repindex]]|`[repindex]`|
|[[repnum]]|`[repnum]`|
|[[send]]|`[send: target-name; content]`|
|[[sep]]|`[sep: @separator]`|
|[[src]]|`[src]`|
|[[step]]|`[step: synchronizer-id]`|
|[[undef]]|`[undef: flag]`|
|[[x]]|`[x: synchronizer-id; synchronizer-type]` or `[x: synchronizer-id]`|
|[[xnew]]|`[xnew: synchronizer-id; synchronizer-type]`|
|[[xnone]]|`[xnone]`|
|[[xpin]]|`[xpin: synchronizer-id]`|
|[[xreset]]|`[xreset: synchronizer-id]`|
|[[xseed]]|`[xseed: synchronizer-id; seed]`|
|[[xunpin]]|`[xunpin: synchronizer-id]`|