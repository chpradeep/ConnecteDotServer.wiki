Welcome to the ConnecteDotServer wiki!
* Master
  * Manage Developers
    * Approve/reject a developer
    * Block/Unblock/Delete a developer
    * Transfer devicetypes to a developer
  * Manage DeviceTypes
    * View all DeviceTypes
      * **GET** all DeviceTypes (sort by **_state_**)
    * Approve a new DeviceType
      * **UPDATE** DeviceType from _testing_ to _production_ 
      * **POST** information notification to master to consider new devicetype
    * Block an active DeviceType
      * **UPDATE** DeviceType from _production_ to _block_ 
      * **GET** all plans having DeviceType (filter by _DeviceType_)
      * **UPDATE** resulted plans status from _active_ t0 _bug_
      * **POST** danger notification to master to modify plans
    * Unblock a blocked DeviceType
      * **UPDATE** DeviceType from _block_ to _production_  
      * **POST** information notification to master to consider unblocked devicetype
    * Delete an active DeviceType
      * **UPDATE** DeviceType from _production_ to _unproduction_ 
      * **UPDATE** resulted plans status from _active_ t0 _bug_
      * **POST** danger notification to master to modify plans

  * Manage Plans
    * Create a new plan
      * **POST** a new plan (with **unique** name , cost , active_state, devicetypes[min:1] and respective count[>0] )
    * Modify a plan
      * **UPDATE** plan_name and/or cost(Modify plan)
    * Block/Unblock/Delete a plan
      * **UPDATE** plan state (Block/Unblock/Delete)
    * Published view
      * **GET** all active plans (sort by **active_state_**)
    * Version view
      * **GET** version series of a plans (**_fetch previos plans iteratively_**)
    * Upgrade a plan
      * **UPDATE** to new plan (cost , devicetypes[min:1], respective count[>0] , previous_plan)
      * **UPDATE** previous plan state to **_old_**
* Developer
  * Manage my own account
    * create developer account
    * reset password
  * Manage devicetypes
    * create a new devicetype
    * request to Release/Block/Unblock/Delete devicetype
    * release new hardware version
    * release new firmware version
    * manage mapping between hardware and firmware versions
  * Manage devices
    * device auto-registration