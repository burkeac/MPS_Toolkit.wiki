The utilities module contains a command line argument parser. This allows for user arguments and options to be interoperated and applied throughout the CLI app. These options and optional arguments are signified using flags.

# Getting started
The API is fairly simple. First, a `ProgramOptions` object must be constructed. The main function’s parameters should be passed into the constructor, as shown:
```c++
int main(int argc, char* argv[]){
     MPS::ProgramOptions Options(argc, argv);
}
```
## Creating Options 
Options can then be added using the following methods `addOption`, `addOption_SF`, or `addOption_LF`. The `addOption` method creates an option that can be triggered using a 'short flag' (a single character) or a 'long flag' (multiple characters). The `addOption_SF` and `addOption_LF` only specify the use of a 'short flag' or a 'long flag' respectively.

## Properties of Options
Each individual option can have properties assigned to it. Currently two properties are supported: `addOptionHelpText` and `numOptionParams`. There are two ways to configure properties. The first way is to use the primary object's methods. The second is to use the proxy object's methods, which allows method chaining. A proxy object is returned by the `addOption`, `addOption_SF`, and `addOption_LF` methods in addition to the proxy object's methods. This proxy contains a pointer to the original object, allowing for modification without significant copying.

### Using the main object's methods
```c++
Options.addOption("i", input);
Options.addOptionHelpText("i", "Some input into the program");
Options.NumOptionParams("input", 1); // notice the first argument can be either the 'short flag' or the 'long flag'
```

### Using the proxy object's methods / method chaining
```c++
Options.addOption("i", input)
       .addOptionHelpText("Some input into the program")
       .NumOptionParams(1); // notice there is no need for the flag to be specified.
```