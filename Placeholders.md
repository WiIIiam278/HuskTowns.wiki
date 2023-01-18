HuskTowns provides placeholders through the [PlaceholderAPI (PAPI) plugin](https://github.com/PlaceholderAPI/PlaceholderAPI) via a [special expansion](https://api.extendedclip.com/expansions/husktowns/).

## Setup
1. Install PAPI and HuskTowns (version 1.3.1+) on your server
2. Run `/papi ecloud download HuskTowns` to download the HuskTowns expansion
   * If that doesn't work, download `HuskTowns-Expansion.jar` from the [PlaceholderAPI eCloud](https://api.extendedclip.com/expansions/husktowns/) and manually place this in your expansions directory under `/plugins/PlaceholderAPI/expansions`
3. Type `/papi reload` or restart the server
4. You will now be able to make use of the supported placeholders (see below)
   * You can test these in-game with the `/papi parse <player> <placeholder>` command

## Placeholders
The followign table contains the available placeholders. You can customise the replacement messages in the plugin locales file. If you wish to customise the Yes/No messages, please edit your PlaceholderAPI config as those are sourced from there.
| Placeholder                                             | Replacement                      | Notes                                                             |
|---------------------------------------------------------|----------------------------------|-------------------------------------------------------------------|
| `%husktowns_town_name%`                                 | `Waterside`                      | Name of town the player is in¹                                    |
| `%husktowns_town_role%`                                 | `Citizen`                        | Name of the role the player has in their town¹                    |
| `%husktowns_town_mayor%`                                | `William278`                     | Name of the player's town mayor¹                                  |
| `%husktowns_town_color%`                                | `#ff1200`                        | Color of the player's town¹                                       |
| `%husktowns_town_members%`                              | `Mark12, William278, MeetThePro` | List of members of the player's town¹                             |
| `%husktowns_town_member_count%`                         | `3`                              | Number of members of the player's town¹                           |
| `%husktowns_town_claim_count%`                          | `4`                              | Number of claims made by the player's town¹                       |
| `%husktowns_town_max_claims%`                           | `6`                              | Maximum number of claims the player's town can make¹              |
| `%husktowns_town_max_members%`                          | `5`                              | Maximum number of members the player's town can have¹             |
| `%husktowns_town_money%`                                | `1230.32`                        | Balance of the player's town¹                                     |
| `%husktowns_town_level_up_cost%`                        | `1500.00`                        | Cost for the player's town's next level up¹                       |
| `%husktowns_town_level%`                                | `1`                              | Current level of the player's town¹                               |
| `%husktowns_town_max_level%`                            | `20`                             | Maximum town level                                                |
| `%husktowns_town_current_location_town%`                | `Tomoeda`                        | Name of the town who owns the claim the player is in²             |
| `%husktowns_town_current_location_can_build%`           | `No`                             | If the player can build in the claim they are in³                 |
| `%husktowns_town_current_location_can_interact%`        | `Yes`                            | If the player can interact in the claim they are in³              |
| `%husktowns_town_current_location_can_open_containers%` | `No`                             | If the player can open containers in the claim they are in³       |
| `%husktowns_town_current_location_claim_type%`          | `Plot`                           | The type of claim they are in (`Claim`, `Plot`, `Farm`)³          |
| `%husktowns_town_current_location_plot_members%`        | `Sakura32, Toya567`              | If this is a plot, the name of members of the plot⁴               |
| `%husktowns_town_current_location_plot_managers%`       | `Sakura32`                       | If this is a plot, the name of managers of the plot⁴              |
| `%husktowns_town_current_location_town_money%`          | `1130.50`                        | Balance of the town who owns the claim the player is in³          |
| `%husktowns_town_current_location_town_level%`          | `3`                              | Level of the town who owns the claim the player is in³            |
| `%husktowns_town_current_location_town_level_up_cost%`  | `2400.00`                        | Cost of the town who owns the claim the player is in to level up³ |
| `%husktowns_town_current_location_town_max_claims%`     | `15`                             | Maximum number of claims of the town the player is in can make³   |
| `%husktowns_town_current_location_town_max_members%`    | `20`                             | Maximum number of members the town the player is in can have³     |


¹ &mdash; Or, `Not in town` if the player is not in a town <br/>
² &mdash; Or, `Wilderness` if they are not standing in a claim <br/>
³ &mdash; Or, `Not in claim` if they are not standing in a claim <br/>
⁴ &mdash; Displays `Not in claim` if they are not standing in a claim and `Not a plot` if they are not in a plot