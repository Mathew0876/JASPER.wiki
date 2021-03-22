# Welcome to the JASPER wiki!

## # Check out the [User Guide!](https://github.com/Mathew0876/JASPER/wiki/User-Guide)
## # Laravel Documentation https://laravel.com/docs/8.x
## # Vagrant Help https://www.vagrantup.com/docs/cli
Homestead vagrant box resides in C:\Users\User\Projects_Laravel\Homestead
To view installed boxes `$ vagrant box list`  
To view state of all active Vagrant environments `$ vagrant global-status`  
To start a Vagrant environment `$ vagrant up [name|id]`  
Changes made in the Vagrantfile to take effect `$ vagrant reload --provision`    
To stop the environment `vagrant halt [name|id]`  
To view the application visit: homestead.test

## # Git Help https://git-scm.com/docs
To view status of branch and files`$ git status`  
To view branches `$ git branch`  
To create local branch `$ git branch [name]`  
To checkout local branch `$ git branch [name]`  
To add files to source control `$ git add [name|*]`  
To commit changes `$ git commit -am"Insert commit message"`  
To push changes `git push --set-upstream origin *set-name-of-remote-branch*`  

## # PHP artisan commands https://laravel.com/docs/8.x/artisan  
To set up the database `php artisan migrate`  
Rollback migrations `php artisan migrate:reset`  
Rollback migrations and run them again `php artisan migrate:refresh`  
Create model `php artisan make:model <model_name> -fmc`  
Create component `php artisan make:component <component_name>`  
Create seeder `php artisan make:seeder <seeder_name>`  

### PHP artisan tinker   
To generate random data `RequirementModel::factory()->create()`  
To create many records `RequirementModel::factory()->count(20)->create()`  

If there are errors related to things not existing try:  
`composer dump-autoload`  
`php artisan route:cache`  
`php artisan view:clear`  
`php artisan config:cache`  
`php artisan optimize`  
To refresh the caches  

## # npm help  
To refresh the cache after making changes to the packages run the following (Vagrant should be halted):   
`rm -rf node_modules`  
`rm package-lock.json`  
`npm cache clear --force`  
`npm install`  

To refresh the cache if dependences have not been modified and package-lock.json exists `npm ci`  
To recompile tailwind and Laravel Mix after making changes to css files `npm run dev` 

## # tailwindcss Help https://tailwindcss.com/
Tailwind components https://tailwindcomponents.com/  
Icons copied from https://heroicons.dev/  

## # PHP Unit Testing
Test files reside in _tests/Feature_ and _tests/Unit_. It is recommended to use a separate database of the same type for the automated tests then the one used for development. The connection properties are found in _phpunit.xml_.   
The test suit can be executed using `php artisan test`  
If unit tests are failing for no reason/database connection, clear the cache `php artisan config:clear`  
You can specify specific functions to run using `php artisan test --filter {name of function}`  
Test classes are created using `php artisan make:test {class name}`  
Note the conventions used where the test file name ends in Test and the function name being with test_  

## # Importing the Requirements Mapping File  
The team developed the mapping from threats to requirements using keywords defined in an Google Spreadsheet  
To use this, first export the Excel file as a CSV  
Then import it into the database instance used following the guide below.  
https://stackoverflow.com/questions/3635166/how-do-i-import-csv-file-into-a-mysql-table (note HelidiSQL is real nice)  
Insure the fields are terminate by `,` , enclosed and escaped by `"` , and terminated by `\r\n`  
An alternate approach is to use database seeder by running `composer install` and then Seed database with RequirementsMap.csv `php artisan db:seed`  