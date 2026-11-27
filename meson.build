# Meson build for libdeflate 1.26: static libdeflate only.
# No libdeflate-gzip/gunzip programs, no tests. No dependencies besides libc.
#
# Mirrors upstream's CMake static library with its defaults: compression,
# decompression, zlib and gzip formats all enabled, not freestanding.
# x86 and ARM optimized code is chosen at run time by libdeflate itself.

project('libdeflate', 'c',
  version: '1.26',
  license: 'MIT',
  meson_version: '>=0.62.0',
  default_options: ['c_std=gnu11'],   # CMAKE_C_STANDARD 11 (with GNU extensions)
)

cc = meson.get_compiler('c')
host_cpu = host_machine.cpu_family()

libdeflate_sources = files(
  'lib/arm/cpu_features.c',
  'lib/utils.c',
  'lib/x86/cpu_features.c',
  'lib/deflate_compress.c',
  'lib/deflate_decompress.c',
  'lib/adler32.c',
  'lib/zlib_compress.c',
  'lib/zlib_decompress.c',
  'lib/crc32.c',
  'lib/gzip_compress.c',
  'lib/gzip_decompress.c',
)

# Upstream's check_assembler_support(): a GCC new enough to emit these
# instructions may be paired with an older binutils that cannot assemble them.
# Same probes, same GCC version thresholds as CMakeLists.txt.
c_args = []
if cc.get_id() == 'gcc' and host_machine.system() != 'windows'
  asm_checks = []
  if host_cpu in ['x86', 'x86_64']
    if cc.version().version_compare('>=8.1')
      asm_checks += [['AVX512VNNI', 'avx512vnni.s'], ['VPCLMULQDQ', 'vpclmulqdq.s']]
    endif
    if cc.version().version_compare('>=12.1')
      asm_checks += [['AVX_VNNI', 'avx_vnni.s']]
    endif
  elif host_cpu == 'aarch64'
    if cc.version().version_compare('>=8.1')
      asm_checks += [['DOTPROD', 'dotprod.s']]
    endif
    if cc.version().version_compare('>=9.1')
      asm_checks += [['SHA3', 'sha3.s']]
    endif
  endif
  foreach a : asm_checks
    r = run_command(cc.cmd_array() + ['-c', '-x', 'assembler', '-o', '/dev/null',
                    meson.current_source_dir() / 'meson' / 'asm' / a[1]], check: false)
    if r.returncode() != 0
      c_args += '-DLIBDEFLATE_ASSEMBLER_DOES_NOT_SUPPORT_' + a[0]
      warning('Your gcc supports @0@ instructions but its assembler does not. Upgrading binutils is recommended.'.format(a[0]))
    endif
  endforeach
endif

# Upstream replaces CMake's release flags (-O3) with "-O2 -DNDEBUG".
# Follow that for optimized builds; leave debug/-Os/... builds alone.
lib_overrides = ['warning_level=1', 'werror=false']
if get_option('optimization') == '3'
  lib_overrides += 'optimization=2'
endif

libdeflate = static_library('deflate', libdeflate_sources,
  c_args: c_args,
  include_directories: include_directories('.'),
  override_options: lib_overrides,
  install: false,
)

# Consumers only see libdeflate.h
subdir('meson/public')

libdeflate_dep = declare_dependency(
  link_with: libdeflate,
  include_directories: libdeflate_public_inc,
  version: meson.project_version(),
)
meson.override_dependency('libdeflate', libdeflate_dep)

summary({
  'assembler fallbacks': c_args.length() == 0 ? 'none needed' : ' '.join(c_args),
}, section: 'libdeflate ' + meson.project_version() + ' (static)')
