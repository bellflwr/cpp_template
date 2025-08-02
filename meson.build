project(
  'cpp_template',
  ['cpp'],
  version: '0.1',
  meson_version: '>= 1.3.0',
  default_options: ['warning_level=3', 'cpp_std=c++20'],
)

src = [
  'src/main.cpp',
]

dependencies = []

incdir = include_directories('include')

exe = executable(
  'cpp_template',
  src,
  install: true,
  dependencies: dependencies,
  include_directories: incdir,
  link_args: ['-g'],
  cpp_args: ['-fdiagnostics-color=always'],
)

test('basic', exe)