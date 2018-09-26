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

***Roles and Actions***
+-----------------+-----------------------+
| Role            | Action                |
+-----------------+-----------------------+
| admin_bid       | accept_bid            |
| admin_bid       | delete_bid            |
| admin_bid       | update_price          |
| admin_bid       | cancel_bid            |
| admin_bid       | create_bid            |
| admin_bid       | read_bid              |
| admin_bid       | create_order          |
| admin_bid       | update_order          |
| admin_bid       | delete_order          |
| admin_bid       | cancel_order          |
| admin_bid       | read_order            |
| admin_location  | create_location       |
| admin_location  | update_location       |
| admin_location  | delete_location       |
| admin_location  | read_location         |
| bidder_bid      | delete_bid            |
| bidder_bid      | update_price          |
| bidder_bid      | cancel_bid            |
| bidder_bid      | create_bid            |
| bidder_bid      | read_bid              |
| bidder_bid      | read_order            |
| carrier_bid     | accept_swap_container |
| carrier_bid     | deny_swap_container   |
| editor_bid      | accept_bid            |
| editor_bid      | update_price          |
| editor_bid      | read_order            |
| editor_location | update_location       |
| editor_location | read_location         |
| owner_bid       | accept_bid            |
| owner_bid       | read_bid              |
| owner_bid       | create_order          |
| owner_bid       | update_order          |
| owner_bid       | delete_order          |
| owner_bid       | cancel_order          |
| owner_bid       | read_order            |
| viewer_bid      | accept_bid            |
| viewer_bid      | read_order            |
| viewer_location | read_location         |