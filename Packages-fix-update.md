- **points_downsampler**:                
  - [x] fixed

- **pointgrey**:                      
fixed with following todo's:
  - [x] for opencv depend on "cv_bridge", http://wiki.ros.org/opencv3 (package.xml)                     
  - [ ] the scripts folder should be renamed to launch and fix the corresponding paths  
  - [ ] change the install directory from scripts to launch in package.xml                     
  - [ ] rename the package folder to autoware_pointgrey_drivers
  - [ ] change the handling of if condition to check for pointgrey sdk 
  - [ ] test the ladybug sdk (unable to test it)

- **ndt_localizer**:                   
depends on filters, registration, ndt_cpu, ndt_gpu. velodyne_pointcloud and autware_msgs.       
  - **filters**: 
    - removed the run dependency with common, added PCL build, run time dependency and added install targets.                  
    - [x] fixed   
  - **ndt_cpu**:    
    - removed the unused dependency with velodyne_pointcloud and common, added install targets.             
    - [x] fixed  
  - **ndt_gpu**:    
    - removed the unused dependency with velodyne_pointcloud and common  
    - **This package cannot be run on ros buildfarm, as this depends on cuda.**           
    - [x] fixed    
  - **registration**:    
    - removed the unused dependency with velodyne_pointcloud and common         
    - [x] fixed  
  - **ndt_tku**: 
    - added glut dep   
    - [x] fixed  
  - **registration**:    
    - removed the unused dependency with velodyne_pointcloud and common         
    - [x] fixed  
             
  fixed (added env variable to extract ros distro) with following todo's:                                 
  - [ ] too many if defs for building the executables

- **runtime_manager**                       
This package depends on vector_map, vector_map_msgs, autoware_msgs, tablet_socket_msgs
  - **tablet_socket_msgs:**
    - [x] fixed               
                        
  Fixed with following todos:                   
  - [ ] move all the launch files to launch folder and add install path in cmake   
  - [ ] enable the runtime dependencies after all packages are fixed

- **road_wizard**                       
This package depends on autoware_msgs, tablet_socket_msgs, vector_map_msgs, roscompile, runtime_manager, vector_map, libvectormap, vector_map_server, waypoint_follower, road_wizard 
  - **libvectormap:**
    - [x] changed the library to build as libvectormap       
    - [x] fixed 
  - [x] fixed       


- **lane_planner**                       
This package depends on autoware_msgs, tablet_socket, tablet_socket_msgs, vector_map, vector_map_msgs, runtime_manager, vector_map, libvectormap, vector_map_server, waypoint_follower, road_wizard 
  - **tablet_socket:**      
    - [x] fixed 
  - **gnss:**      
    - [x] fixed 
  - [x] fixed   

- **astar_planner**                             
This package depends on waypoint_follower, vector_map, vector_map_msgs, autoware_msgs, tablet_socket_msgs
  - [x] fixed

- **waypoint_maker**                 
This package depends on   waypoint_follower, vector_map, lane_planner, autoware_msgs
  - [x] fixed

- **as**             
This package depends on dbw_mkz_msgs    
  - [x] removed the explicit check of 'module_comm_msgs' in CMakeLists.txt, this is not required as it is dependency build will of course fail.
  - [x] fixed 

- **image_processor**
  - [x] corrected the install targets and dependecies
  - [x] fixed

- **xsens**
This package depends on custom_msgs
  - **custom_msgs:**      
    - [x] fixed 
  - [x] fixed

- **points_preprocessor**
  - [x] fixed

- **decision_maker**
This package depends on `autoware_msgs` `vector_map_msgs` `amathutils` `state` `vector_map` 
  - **amathutils:**
      - [x] fixed
  - **state:**
      - [x] fixed
  - [x] fixed
 
