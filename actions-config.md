## Actions Config Example
* (!) Every Action Parameter name MUST starts with '~' and ends with ':'
* (!) Parameter value MUST ends with ';'
<pre>
actions:
  # Your custom actions section name. Must be unique.
  # You can create many sections with different actions and then switch between them.
  default:
    # Defines the targets for 'action-executors'
    target-selectors:
      # Custom target selector name. Used in 'action-executors' to define the action target.
      any:
      - '[RADIUS] ~distance: 20; ~allow-self: false; ~entity-type: pig;'
      self:
      - '[SELF]'
    # List of conditions that are required for actions to be executed.
    conditions:
      list: []
      # Name of the actions section (see above, like 'default') where it will jump when condition checks are failed.
      # You can set non-existent section name to interrupt the next actions.
      actions-on-fail: 'null'
    # Executes the specified actions with custom parameters.
    action-executors:
    - '[COMMAND_CONSOLE] ~message: smite %target%; ~target: any;'
    - '[PROJECTILE] ~name: SHULKER_BULLET; ~target: any; ~speed: 3.5;'
    - '[PARTICLE_LINE] ~offset: 0.1,0,0.1; ~speed: 0; ~name: FLAME; ~target: any; ~amount: 50;'
    - '[POTION] ~name: JUMP; ~amount: 2; ~duration: 200; ~target: any;'
    - '[BURN] ~duration: 0; ~target: any;'
    - '[SOUND] ~name: ENTITY_WOLF_AMBIENT; ~target: any;'
</pre>