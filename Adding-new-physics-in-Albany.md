This will be the instruction on adding new physics(problems) into ALbany. It could also be served as a instruction on adding new evaluators into Albany.  

Please update the following source files. The information in the bracket indicates how many places should be updated to reflect the addition. Find string 'TDM','LandIce' or 'LCM' to know the specific locations.    
 - Albany/src/problems/Albany_ProblemFactory.cpp, add [ProjectName] (2 places).   
 - Albany/CMakeList.txt (1 place).   
 - Albany/src/CMakeList.txt (2 places).   
 - Albany/src/{ProjectName}/CMakeList.txt.   
Then modify correct cmake script to include the corresponding new project.   
  

To add tests into Albany.   
 - test/large/CMakelist.txt：  IF(TDM), add subdirectory.   
 - test/large/TDM/CMakeLists.txt, add subdirectory.   
 - test/large/TDM/BarePlate : get_file_name_component.   
			        configure_file() add all source files into binary files.   
			        add_test() (serial albnay or albany).   