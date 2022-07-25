*Overview*

- Refer to this wiki for configuration before merging hpmicro's board-level support packages into the zephyr master branch. 
- This wiki is voided when the merge is complete.

*Operation*

- Refer to the [zephyr documentation](https://docs.zephyrproject.org/latest/develop/getting_started/index.html) for all basic operations until you can build the Blinky Sample.

- Use git to open the local zehyr branch and add the remote with the following command:

 ```git remote add hpmicro_origin git@github.com:hpmicro/zephyr.git```

- Check out the hpmicro branch with the following command:

 ```git checkout -b hpmicro_branch hpmicro_origin/feature/add_hpmicro_device_support```

- Return to the `zephyrproject` directory and execute the `west update` command.

- Switch to the `samples/hello_world` directory and run the following command to compile the project:

 ```west build -b hpm6750evkmini```

- Support documentation under the reference directory `boards/riscv/hpm6750evkmini/doc`.