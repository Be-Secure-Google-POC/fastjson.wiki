# Instructions on local build

## Assumptions 

The end user will have the following installed in their local system.

- JDK [8]
- Maven [3.6.3]
- Git [Latest]

Follow the steps given below to perform a local build.

1. Run the below command to clone the repo.

    `git clone https://github.com/Be-Secure-Google-POC/fastjson`

    After cloning, the folder `fastjson` should be available in the present working directory.

2. Move into the repo using the below command.

    `cd fastjson`

3. Run the below command to checkout to the branch containing patches from 1.2.69

    `git checkout v1.2.24-BeSp2.0`

4. Run the below command to perform the build.

    `mvn compile`
    `mvn package`

    At the end of the build, `target` folder will be created. This folder will contain `.jar` files that can be used to import fastjson into any project.

