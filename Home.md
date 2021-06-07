Welcome to CustomShop's wiki! This wiki serves as a guide/documentation for both server owners and players.

## Commands

The plugin provides the following commands:

-   `/customshop newshop` - Opens up a shop creation GUI with available designs
    for players to choose from.
-   `/customshop removeshop` - An alternative way of removing shops that you own
    other than breaking the shop manually.
-   `/customshop gettotal` - Get the total number of shops that you owned.
-   `/customshop newadminshop` - Opens up an admin shop creation GUI with all
    designs for players to choose from.
-   `/customshop setcount <player> <count>` - Sets the total shops owned count
    of a player.
-   `/customshop lockall <player>` - Locks all the available designs of a player.
-   `/customshop reload` - Reloads plugin configurations.

## Permissions

-   `customshop.createshop` - User able to create non-admin custom shops. Set to true by default.
-   `customshop.lockall` - User able to lock all custom shops of a player.
-   `customshop.setcount` - User able to set the shop count of a player.
-   `customshop.reload` - User able to reload configuration of the plugin.
-   `customshop.admin` - User able to perform all commands (All previous 3 permissions as children set to true), destroy/access owner's view 
    of any custom shop, and create admin shops.