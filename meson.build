project('shitless-editor', 'cpp',
        version: '0.1.0',
        license: 'GPL-3.0-or-later',
        default_options: [ 'cpp_std=c++26', 'warning_level=3' ])

subdir('src')
executable('seditor', src,
           include_directories: include_directories('.'), install: true)