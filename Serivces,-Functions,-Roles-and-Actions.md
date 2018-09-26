| Service     | Function | Action                | Role |
| ----------- | -------- | --------------------- | ------------ |
| Bidding     |          |                       |              |
|             | bid      |                       |                |
|             |          | accept_bid            | `admin_bid`              `editor_bid` |         
|             |          | delete_bid            | `admin_bid` `bidder_bid`  |
|             |          | update_price          | `admin_bid` `bidder_bid` `editor_bid` |
|             |          | cancel_bid            | `admin_bid` `bidder_bid` |
|             |          | create_bid            | `admin_bid` `bidder_bid` |
|             |          | read_bid              | `admin_bid` `bidder_bid` |
|             |          | accept_swap_container |                                       `carrier_bid` |
|             |          | deny_swap_container   |                                       `carrier_bid`|
|             | order    |                       |                   |
|             |          | create_order          | `admin_bid` |
|             |          | update_order          | `admin_bid` |
|             |          | delete_order          | `admin_bid` |
|             |          | cancel_order          | `admin_bid` |
|             |          | read_order            | `admin_bid` `bidder_bid` `editor_bid` |
| Localtion   |          |                       |                 |
|             | manage   |                       |                 |
|             |          | create_location       | `admin_location` |                                   
|             |          | update_location       | `admin_location`                                     `editor_location` |
|             |          | delete_location       | `admin_location` |
|             |          | read_location         | `admin_location`                                     `editor_location` |