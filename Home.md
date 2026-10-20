git submodule update --init --recursive  

# obs-studio\cmake\windows\architecture.cmake  
if(DEFINED OBS_VERSION_OVERRIDE)   
  set(_obs_version_override_arg "-DOBS_VERSION_OVERRIDE:STRING=${OBS_VERSION_OVERRIDE}")  
endif()  

<img width="808" height="826" alt="image" src="https://github.com/user-attachments/assets/01d5b0ae-df07-4711-8140-764dc35cf448" />



cmake --fresh -DOBS_VERSION_OVERRIDE:STRING=32.0.0 --preset windows-x64