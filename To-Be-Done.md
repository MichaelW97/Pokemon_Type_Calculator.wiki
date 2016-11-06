#APPLICATION SIDE:

##Needs improving:

    [C#]
        UI (I don't know good UI)

##Form + functionality for:

    [C#]
        Two 'mons type coverage
            Pick two dual types
            Return defensive + offensive typing's (same as def/off calc form)
            Gives a calculation based on how well they perform together
                Will determine any covered weakness by partner 'mon
                Will determine if the team 'full counter' a type / vice versa getting countered by
        Every type combo output at once
            Displays list of all types + rating
            Displays two 'mon coverage list + rating
        Raw Type Table
            Gives rating for each type
            Will eventually include a link to 'mon with type and type analysis + move list

##Functionality for:

    [C#]
        Calculating 'mon stats at each level/ev/iv
            This will mostly be the formula from the wiki or where ever
            Will be implemented into objects library
        Graphing attack score against defensive score for every type
            May eventually be a form
            

#INFO/DATA GATHERING SIDE:

##DB or other sheet:

    [C# compatible data sheet]
        List of all 'mons
            Name                                                                  
            Types
                If single type, the second type has to be set to "Null"
                Different types across different regions if applicable
            Base stats
                Base stats for most current version
                Mega stats if applicable
                Stats across different versions if applicable
            Move list
                Based on current list
                List for other versions if applicable
            Locations across different regions

##GH repo stuff:

    [text/wiki]
        Licensing info
        How to run an effective open-source project
        How to make good UI
        Reformat/learn markdown and make it all look prett

#GENERAL/OTHER:

##General project stuff:

    Organise/create roles for people that are actively working on the project
    Set up some sort of space for the contributors to better communicate   
    Try to get more people on board to help contribute in any way
    Set up {social media platform} account
        Static page/account ATM, nothing of note really has happened so dont need to post anything
    Think of other things to add to project
    

#END GOALS FOR PROJECT:

    Will be able to give user all relevant information about every 'mon/type/move/ability etc.
    Will provide user with the ability to calculate any dual typing/team typing/'core' typing.
    Will provide user with a simple (single number calculation) and complex (provides typing charts + weakness/resistances) analysis of two partner 'mon based on type coverage.
    Will provide user a means to create a full team and get a typing charts for all 'mons.