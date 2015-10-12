The theme by default has a `.travis.yml` file where the configuration is saved, from there will run the task: [`gulp ci`](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Continuous-Integration-(CI)#ci) in order to see if the theme is following the rules specified in each tasks. 

 - It will install all the required `node` modules before any other script.
 - Travis will use `php 5.3` to execute the tasks. Basically because we need to set up the `composer` dependencies in order to enable the execution of the PHPCodeSniffer.
 - Once the execution of the `composer` has complete, it will run the task to validate the follow of the guidelines of each type of file. 