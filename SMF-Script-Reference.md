# SMF Script Reference (WIP)
## Supplementary scripts
### Math
#### Dual quaternion
> ```smf_dq_multiply(R, S, targetDQ)```

Multiply S by R, store the result in targetDQ.

```targetDQ = R * S;```

For transforms this means "first apply S, then R".

> ```smf_dq_get_conjugate(DQ, targetDQ)```

Get the conjugate of DQ and store the result in targetDQ.

The DQ conjugate is defined as: 
```dq* = dqr* + dqd* ϵ```

(i.e. take the conjugate of both the real and the dual quaternion)
## Skeletal animation
### Rigging
> ```rig_create()```

Create a new rig and return its index.

### Supplementary scripts
> ```_anim_rig_update_node(rigIndex, nodeIndex)```

Update node `nodeIndex` in rig `rigIndex`.
This updates a couple of important values of the node: 

* WorldDQConjugate
* LocalDQ
* LocalDQConjugate

When the node is a bone its orientation is taken from the vector from its parent to itself.
In that case the node DQ is updated based on that information.

> ```anim_rig_update_bindmap(rigIndex)```

Update the bindmap for the given `rigIndex`.
