This will be the instruction on adding new physics(problems) into ALbany. It could also be served as a instruction on adding new evaluators into Albany
Albany/src/problems/Albany_ProblemFactory.cpp, add TDM (2 places)
Albany/CMakeList.txt (1 place)
Albany/src/CMakeList.txt (2 places)
Albany/src/{ProjectName}/CMakeList.txt
modify correct config file to include project tdm


To add tests into Albany
test/large/CMakelist.txt：  IF(TDM), add subdirectory
test/large/TDM/CMakeLists.txt, add subdirectory
test/large/TDM/BarePlate : get_file_name_component
			        configure_file() add all source files into binary files
			        add_test() (serial albnay or albany)