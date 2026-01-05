find_package(PkgConfig)

add_executable (
    kellersensoren
    kellersensoren.cpp
    )

target_link_libraries (
    kellersensoren 
    wiringPi
    wiringPiDev
    argh
    )

install(
    TARGETS kellersensoren
    RUNTIME DESTINATION bin
    )
