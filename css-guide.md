# CSS Guide
## element
### element classification
1. replaced property

    - replaced -- img, input
    - nonreplaced -- most of others
2. role property

    - block-level hn/p/div...
    - inline-level span/em/strong/input/button...
### style type
1. inline style
2. inner style
3. outer style
    ```
    <link rel="stylesheet" type="text/css" media="all" href="style.css"/>
    ```
    - rel | relation
    - media | media query statement (see[media query]()
    
## media query
statement: device(max-width=960px)

device: all/ aural/ braille/ embosssed/ handheld/ print/ projection/ screen/ tty/ tv

max-width/ max-device-width