> JULES:What country are you from? 
> BRETT: What? What? Wh - ? 
> JULES: "What" ain't no country I've ever heard of. They speak English in What? 
>
>-- Pulp Fiction

#Overview
The Language Dictionary contains a description of the language's syntax in an XML format. Where the API dictionary is a description of what you can say, this is a description of how to say it. This is almost definitely going to be much, much shorter than the API dictionary. It includes the following elements, each of which is described in detail further down.
1. A `name` attribute
1. A list of reserved words to never be used as a name for anything ever.
1. The indenting string.
1. A list of formats, where each format specifies an ordered list of pieces, some of which could be other formats. This is similar in concept to grammar formalisms like Backus-Naur Form. Languages dictionaries are required to contain a `format` with an id of "file" and at least one of "singleComment" or "blockComment"