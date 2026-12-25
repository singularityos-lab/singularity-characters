project('singularity-characters', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-characters"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gnome = import('gnome')

  gtk_dep = dependency('sit-1')
  gee_dep = dependency('gee-0.8')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  resources = gnome.compile_resources(
    'singularity-characters-resources',
    'legacy/resources/dev.sinty.characters.gresource.xml',
    source_dir: [meson.current_source_dir() / 'data', meson.current_source_dir() / 'data' / 'icons'],
  )

  executable('singularity-characters',
    files('legacy/src/database.vala', 'legacy/src/search.vala', 'legacy/src/agent_intents.vala', 'legacy/src/app.vala', 'legacy/src/window.vala') + [resources],
    dependencies: [gtk_dep, gee_dep, libsingularity_dep],
    install: true
  )

  database_test = executable('characters-test',
    files('legacy/src/database.vala', 'legacy/tests/database_test.vala'),
    dependencies: [gee_dep, dependency('gio-2.0')],
  )
  test('characters', database_test, env: ['CHARACTERS_DATA=' + meson.current_source_dir() / 'data' / 'characters.tsv'])

  shared_module('singularity-characters-widget',
    files('legacy/widget/recent_widget.vala'),
    dependencies: [gtk_dep, libsingularity_dep],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-characters', check: true)
  custom_target('singularity-characters',
    output: 'singularity-characters',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-characters', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-characters',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

install_data('data/dev.sinty.characters.desktop',
  install_dir: get_option('datadir') / 'applications'
)

foundation_widget = get_option('foundation_widget')

if not get_option('legacy_vala') and foundation_widget == ''
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'widget', check: true)
  widget_bundle = custom_target('widget-bundle',
    output: 'widget-bundle',
    command: [find_program('foundationc'), 'build-library', meson.current_source_dir() / 'widget',
              '--backend', 'llvm', '--kind', 'shared', '-o', '@OUTPUT@'],
    build_always_stale: true
  )
  custom_target('widget-module',
    input: widget_bundle,
    output: 'libsingularity-characters-widget.so',
    command: ['cp', '@INPUT@' / 'lib' / 'libsingularity_characters_widget.so', '@OUTPUT@'],
    build_by_default: true,
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
elif not get_option('legacy_vala')
  install_data(foundation_widget,
    rename: 'libsingularity-characters-widget.so',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
endif

install_data('widget/dev.sinty.characters.recent.widget',
  install_dir: get_option('datadir') / 'singularity' / 'widgets'
)

install_data('data/dev.sinty.characters.search-provider.ini',
  rename: 'dev.sinty.characters.ini',
  install_dir: get_option('datadir') / 'singularity' / 'search-providers'
)

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.characters.service.in',
  output: 'dev.sinty.characters.service',
  configuration: service_conf,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/characters.tsv',
  install_dir: get_option('datadir') / 'singularity-characters'
)

install_subdir('data/icons/symbolic',
  install_dir: get_option('datadir') / 'singularity-characters' / 'icons',
  strip_directory: true
)

install_data('data/dev.sinty.characters.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

install_data('data/icons/dev.sinty.characters.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.characters.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
