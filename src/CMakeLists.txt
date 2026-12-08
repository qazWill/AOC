# Create the executable from your source files
add_executable(day7
    day7.cpp
)

# Tell the compiler where to find headers in the root include/ folder
target_include_directories(my_app PRIVATE
    ${PROJECT_SOURCE_DIR}/include
)
