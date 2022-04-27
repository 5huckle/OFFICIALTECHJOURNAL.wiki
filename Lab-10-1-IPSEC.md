## Default Routes

ip route 0.0.0.0 0.0.0.0 dest_network (could be an interface but a destination network is better)

## Creating an Access-List

champ-router(config)# access-list number permit ip src_net  src_mask_wildcard  dst_net  dst_mask_wildcard 

## 