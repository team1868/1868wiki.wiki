## Setup


### Project Creation

This assumes you’ve followed the environment setup guide



1. Use WPI lib project template or the robot builder tool to structure your project
2. Add vendor dependencies (every season these should be updated so do not copy them from old projects)
3. Add [clang format file](https://github.com/team1868/1868wiki/blob/main/.clang-format) in the project's root directory
4. Add [pre-commit configuration file](https://github.com/team1868/1868wiki/blob/main/.pre-commit-config.yaml) in the project's root directory
5. Install pre-commit using `pre-commit install`
6. (optional) Add workflows from previous projects .github directory for extra checks and repository configurations


### Cloning an Existing Repository



1. `git clone <repo url>`
2. `cd <repo directory>`
3. `pre-commit install`

### Update a branch to match what's on github.com

1. `git checkout <branch name>`
2. `git pull`

### Bring a branch up to date with `main`

1. `git fetch origin`
2. `git checkout <branch name>`
3. `git merge origin/main`
4. `:wq` -- to resolve the message that pops up



## General


### Tooling



1. VScode
    1. Integrated developer environment (IDE) that integrates with WPILIB
2. Clang format
    1. We use clang-format to auto format our code using a [custom clang-format file](https://github.com/team1868/1868wiki/blob/main/.clang-format). With the `xaver.clang-format` vscode plugin installed, use `shift + option + f` on mac and `alt + shift + f` on windows to auto-format the current file.
3. Pre-commit
    1. Pre-commit forces your files to be formatted before committing them
4. Photon vision
    1. 3’rd party vision library
5. CTRE libraries (Phoenix)
6. REV libraries


## Contribution Standards


### Github etiquette and guidelines



* `main` is the default branch
    * The default branch will be protected, blocking direct pushes
    * Use PR’s to merge code into the `main` branch
* All PR’s should
    * Be reviewed by a lead or a mentor before merging
        * Designated repository admins may bypass merge checks and review requirement
    * Be built locally and tests ran
        * CI will run and catch errors, but should be used as verification rather than testing
        * Build errors should never be merged into main
* All work and development should happen in feature branches
    * Feature branches should be named `{your name or github userid}/{branch_name}`
    * Branches without username prefixes are reserved for releases and joint development branches
    * After the PR is merged, delete the feature branch
* Do not fork private repositories!
* Github projects – project management solution
    * How we’ll track tasks, issues, and development for the 2023 season
    * Assign yourself tasks and update those tasks upon completion
    * Tag PR’s with keywords to link them to issues
        * close
        * closes
        * closed
        * fix
        * fixes
        * fixed
        * resolve
        * resolves
        * resolved


### File Naming Conventions



* Directory structure of files will be reviewed on a per project basis. Library like code that is more independent of the specific robot implementation should usually be contained in directories that make it easy to copy/port to other projects
    * Directories should be lowercase
    * Logical groups of commands should collected in a directory within `cpp/commands/grouping`
    * The [swerve code repository developed for 2023](https://github.com/team1868/swerve1868) is currently the best example for directory structure
* Subsystem class definition (`.cpp`) and class declaration (`.h`) should be in dedicated files named to match the class contained
* Base commands should be defined within dedicated files named to match the command contained
* Multiple parallel or sequential command groups may be defined or declared within a single file
    * Command must be logically grouped and may be split depending on total file length
    * Name the file something that encapsulates the logical group of commands
* Multiple commands that enhance and extend a base command may be defined or declared within a single file
    * Commands must stay logically grouped and may be split depending on total file length
    * Name the file something that encapsulates the logical group of commands
* Constant and configuration value headers should be named in `ALL_CAPS.h`
    * `PORTS` files contain sensor/motor ID and port numbers
    * `CONFS` files contain constants used by .h files in declaration
    * `CONSTS` files contain constants used in implementation and definition


## Code Standards


### General



1. Code flow
    1. Code should be simplistic, logically organized, and self explanatory
    2. Organizing groups of logical operations and functions prevents monolithic functions
        1. e.g. grouping the smartdashboard initialization actions and grouping the smartdashboard update actions in their own functions makes the code more readable by reducing the length of constructor and periodic functions
2. Code commenting
    1. Well written code that logically flows should not necessitate consistent commenting
    2. If commenting out a large block of code, comment and note why it’s commented and why it should remain in the code commented out rather than deleted entirely
    3. Use comment keywords to make specific tasks easy to find
        1. TODO in the line before with a short description of what needs to be done or an issue number
        2. TUNE for values that need to be verified and potentially retuned
        3. COMPCHECK for values that need to be verified and retuned at every competition
3. Logical naming
    1. Variables should be logically and intuitively names (see Variable Naming Conventions section)
4. Units and typing
    1. Strict typing should be used wherever possible
        1. Hold onto the type for as long as possible, only converting to a raw double value when invoking a library function
    2. In code, the following units are Space Cookie defaults
        1. Distance = Meters
        2. Rotation = Degrees
        3. Voltage = Volts
        4. Resistance = Ohms


### Variable Naming Conventions



* Local variables should use `camelCase` formatting
    * Units should not be included in the variable name, strict typing should handle this info for us
* Functions should use `CapitalCase` formatting
* Class names should use `CapitalCase`
    * For classes that are questionably 1 or 2 words, please assume they are 1 word
        * `Controlboard` rather than `ControlBoard`
        * `Drivetrain` rather than `DriveTrain`
    * Subsystem names should be nouns, 1 word, and kept as simple and generic as possible
    * Subsystem names should capture the main function rather than the specific years implementation (`Drivetrain` rather than `Swerve`)
* All member variables should use a `_` prefix to the camelCase name – e.g. `_variableName`
* Global and static class constants should be ALL_CAPITAL_LETTERS_WITH_UNDERSCORES
    * const variables should follow standard member variable naming
* Enums typenames should follow class naming convention (`CapitalCase`)
    * Enum values should follow global and static class naming convention (`ALL_CAPS`)


### Coding conventions:



* Auto typing may be used for local variables within functions
    * In general use auto when
        * Receiving a value from a function (`auto val = function(example);`)
        * Getting a derived type from a unit operation (`auto speed = 5_m / 1_s;`).
* Right `const` definitions where possible
    * `double const` (rather than `const double`)
* Use [ternary functions](https://www.w3schools.com/cpp/cpp_conditions_shorthand.asp) liberally
    * Code readability is a top priority, ternary functions usually improve code readability but there are edge cases where if else statements are acceptable
* Spaces not tabs, vscode will automatically convert them with correct configuration
    * 4 spaces indent for standard tab
    * 3 space indent on public, private, and other keywords
* Empty newline at end of file
* #include can use `<>` or `""` around the include file name and path. We will try to be consistent and use `""` for any header files written by us and `<>` for library level header files from C++ standard lib or the various FRC specific vendor libraries.
    * Includes should be grouped `<>` vs. `""` syntax and alphabetized within those groups
* Use minimal headers everywhere
    * .h files should only include the headers necessary to declare the class
    * Header files necessary to define the class should be added to the `.cpp` file
    * Minimizing the number of includes and optimizing the location of the includes has a huge impact on build times

TODO better examples

[Example .h file](https://github.com/team1868/swerve365/blob/main/src/main/include/subsystems/VisionController.h)
[Example .cpp file](https://github.com/team1868/swerve365/blob/main/src/main/cpp/subsystems/Drivetrain.cpp)



* Namespace usage
    * Use namespaces whenever unit libraries are included
    * Use namespace when necessary to improve readability
        * e.g. long chains of  namespaces from the ctre library
    * We never utilize`using namespace std` or `using namespace frc`
* Explicit memory management
    * The `new` operator should never be used!!!!!!!!
* Constructors
    * Constructors should use initializer lists whenever possible
    * Any object that relies on constexpr values pulled from a constants header should be initialized in the .h file rather than in the constructor
        * The order in which they are declared should match the order of the arguments and order of initialization

TODO add example



* References vs raw pointers vs raw objects
    * The robot container should own the raw subsystem objects
        * Subsystem objects can own other systems, sensors, motor, and other objects
    * References are passed to subsystems and commands
    * Constructors for subsystems and commands should only be ran once
    * In general, there should be very few to no pointers usage in the robot code
        * All pointer usage should be used in context of a 3’rd party library call
    * 2023 code and 2022 released is a good example of this done properly

 
```
class RobotContainer {
   public:
    Subsystem1 _subsystem1{};
    Subsystem2 _subsystem2{};
    Subsystem3 _subsystem3{};

    Command1 _command1{_subsystem1};
    Command2 _command2{_subsystem1, _subsystem2};
    Command3 _command3{_subsystem3};
};
```

Subsystems are passed by reference to commands and commands store that reference. That reference should be private
```
class ExampleCommand : {
   public:
    ExampleCommand(Drivetrain& drivetrain, Controlboard& controlboard) : _drivetrain{drivetrain}, _controlboard{controlboard} {}

   private:
    Drivetrain& _drivetrain;
    Controlboard& _controlboard;
};
```