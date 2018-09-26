| Service     | Function | Action                | Role |
| ----------- | -------- | --------------------- | ------------ |
| Bidding     |          |                       |              |
|             | bid      |                       |              |
|             |          | accept_bid            | `admin_bid` `editor_bid` `owner_bid` `viewer_bid` |         
|             |          | delete_bid            | `admin_bid` `bidder_bid`  |
|             |          | update_price          | `admin_bid` `bidder_bid` `editor_bid` |
|             |          | cancel_bid            | `admin_bid` `bidder_bid` |
|             |          | create_bid            | `admin_bid` `bidder_bid` |
|             |          | read_bid              | `admin_bid` `bidder_bid` `owner_bid` |
|             |          | accept_swap_container | `carrier_bid` |
|             |          | deny_swap_container   | `carrier_bid`|
|             | order    |                       |                   |
|             |          | create_order          | `admin_bid` `owner_bid` |
|             |          | update_order          | `admin_bid` `owner_bid` |
|             |          | delete_order          | `admin_bid` `owner_bid` |
|             |          | cancel_order          | `admin_bid` `owner_bid` |
|             |          | read_order            | `admin_bid` `bidder_bid` `editor_bid` `owner_bid` `viewer_bid` |
| Localtion   |          |                       |                 |
|             | manage   |                       |                 |
|             |          | create_location       | `admin_location` |                                   
|             |          | update_location       | `admin_location` `editor_location` |
|             |          | delete_location       | `admin_location` |
|             |          | read_location         | `admin_location` `editor_location` `viewer_bid`|


| Role              | Action                |
|-----------------  |-----------------------|
| `admin_bid`       |                       |
|                   | accept_bid            |
|                   | delete_bid            |
|                   | update_price          |
|                   | cancel_bid            |
|                   | create_bid            |
|                   | read_bid              |
|                   | create_order          |
|                   | update_order          |
|                   | delete_order          |
|                   | cancel_order          |
|                   | read_order            |
| `admin_location`  |                       |
|                   | create_location       |
|                   | update_location       |
|                   | delete_location       |
|                   | read_location         |
| `bidder_bid`      |                       |
|                   | delete_bid            |
|                   | update_price          |
|                   | cancel_bid            |
|                   | create_bid            |
|                   | read_bid              |
|                   | read_order            |
| `carrier_bid`     |                       |
|                   | accept_swap_container |
|                   | deny_swap_container   |
| `editor_bid`      |                       |
|                   | accept_bid            |
|                   | update_price          |
|                   | read_order            |
| `editor_location` |                       |
|                   | update_location       |
|                   | read_location         |
| `owner_bid`       |                       |
|                   | accept_bid            |
|                   | read_bid              |
|                   | create_order          |
|                   | update_order          |
|                   | delete_order          |
|                   | cancel_order          |
|                   | read_order            |
| `viewer_bid`      |                       |
|                   | accept_bid            |
|                   | read_order            |
| `viewer_location` |                       |
|                   | read_location         |