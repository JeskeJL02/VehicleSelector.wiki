Welcome to the VehicleSelector wiki!

Working Demo: http://vehicleselectorapp.azurewebsites.net

### Future Improvements:
* Cache each model array when loaded, minimizing reloads. 
* Add 'loading' animation.
* Structure promises around the the search list 
  * Current: $http promise =then> replace $scope search list
  * Future: clear $scope list =then> $http promise =then> populate $scope search list

