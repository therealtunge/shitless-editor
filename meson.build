project('shitless-editor', 'cpp',
        version: '0.1.0',
        license: 'GPL-3.0-or-later',
        default_options: [ 'cpp_std=c++26', 'warning_level=3' ])

sdl3     = dependency('sdl3')
sdl3_ttf = dependency('sdl3_ttf', fallback: [ 'sdl3_ttf', 'sdl3_ttf_dep' ])

subdir('src')
executable('seditor', src,
           include_directories: include_directories('.'),
           install:             true,
           dependencies:        [ sdl3, sdl3_ttf ])