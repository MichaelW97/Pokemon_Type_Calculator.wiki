Needs improving:

    [C#]
        Offensive score needs more meaning
        UI (I don't know good UI)
        wiki information

Form + functionality for:

    [C#]
        Two 'mons type coverage
            pick two dual types
            return defensive + offensive typing's (same as def/off calc form)
            gives a calulation based on how well they perform together
                will determine any covered weakness by partner 'mon
                will determine if the team 'full counter' a type / vice versa getting countered by
        Every type combo output at once
            displays list of all types + rating
            will display two 'mon coverage list as well (seperate forms) + rating
        Raw Type Table
            gives rating for each type
            will eventually include a link to 'mon with type and type analysis + move list + other generic non-stats info

Functionality for:

    [C#]
        Calculating pokemon stats at each level/ev/iv
            this will mostly be the formula from the wiki or where ever
            will be implemented into objects library

Information/gathering for:

    [C# compatible data sheet]
        list of all pokemon
            Name                                                                  
            Types
                If single type, the second type has to be set to "Null"
                different types across different regions if applicable
            Base stats
                base stats for most current version
                Mega stats if applicable
                stats across different versions if applicable
            Move list
                based on current list
                list for other versions if applicable
            Locations across different regions
    [text/wiki]
        how to make good UI
        how to write better code etc


End Goals;
will be able to give user all relevant information about every pokemon/type/move/ability etc.
will provide user with the ability to calculate any dual typing/team typing/'core' typing.
will provide user with a simple (single number calculation) and complex (provides typing charts + weakness/resistances) analysis of two partner 'mon based on type coverage.
will provide user a means to create a full team and get a typing charts for all 'mons.