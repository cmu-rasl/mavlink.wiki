To add a new mavlink message to the cmu_mavlink dialect, 

1. Append the message definition in `message_definitions/v1.0/cmu_mavlink.xml`
Follow instructions on <http://qgroundcontrol.org/mavlink/create_new_mavlink_message> to determine the XML format.

2. Confirm that the new message is being built.
Use the mavgen utility to confirm that you can build the cmu_mavlink dialect. Remember to add the mavlink repo to your `PYTHONPATH`  
`python -m mavgenerate`

3. Commit and push the change.

4. Checkout the c_library repo into the folder  
    `mkdir -p include/mavlink/v1.0/`  
    `cd include/mavlink/v1.0`  
    `git clone git@github.com:cmu-rasl/c_library.git`  
    `cd ../../../`  

4. Update the c_library automatically using the script
From the mavlink folder, run   
`./scripts/update_c_library.sh`

