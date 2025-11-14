project(MiniClock)
cmake_minimum_required(VERSION 3.13)

add_compile_options(-fno-exceptions -fno-rtti)

find_package(PkgConfig REQUIRED)
pkg_check_modules(gtk4 REQUIRED IMPORTED_TARGET gtk4)
pkg_check_modules(adwaita REQUIRED IMPORTED_TARGET libadwaita-1)


find_package(peel REQUIRED)
peel_generate(Adw 1 RECURSIVE)

add_executable(MiniClock
    main.cpp
)

target_link_libraries(MiniClock PRIVATE
    PkgConfig::gtk4
    PkgConfig::adwaita
    peel::Adw
)

install(TARGETS MiniClock)

