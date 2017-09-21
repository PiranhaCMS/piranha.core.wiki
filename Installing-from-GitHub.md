If you want to get your hands on the latest version and/or maybe contribute to the project the best way is to **fork** the repo to your user account and get going.

## Clone and start

Getting started with the source code is easy. After you've clone the repository, simply perform the following steps on your development machine.

    > git clone <your repo here>
    > cd piranha.core
    > dotnet restore
    > dotnet build
    > cd examples/CoreWeb
    > dotnet run

## Build and update assets

If you want to update any `css` or `javascript` files in the **manager** or **example** project you need to get the neccessary components for it. You can do this with the following steps.

    > cd piranha.core/core/Piranha.Manager
    > npm install
    > bower install
    > cd ../../examples/CoreWeb
    > npm install
    > bower install

To update the assets both of these projects uses `gulp` which has the same setup for both projects.

    > gulp min:css  // combines, compiles & minimizes the less files
    > gulp min:js   // combines & minimizes the javscript files

## Contributing

The easiest way to keep things (i.e commit history) clean is to use the following approach:

1. **Never** write any code in your `master` branch
2. When writing code, do it in a specific feature branch
3. Send your pull request from that feature branch
4. After your pull request has been accepted, sync the changes into master from the upstream remote
5. Delete you feature branch
6. Again, **NEVER** write any code in your `master` branch ;)