from building import *

cwd = GetCurrentDir()

src = []
CPPPATH = [
    cwd + '/CMSIS/CORE',
]

group = DefineGroup('CMSIS', src, depend = ['PKG_USING_MM32L0XX_CMSIS'], CPPPATH = CPPPATH)

Return('group')
