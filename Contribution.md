<a name='Contribution'/>

Status: outdated, needs an update for v0.5 where all these definitions are external.

## Target definitions
To generalize MCU's, there's a target definition available. The target name does not change based on the tool used. There's file board_definitions, where are all boards supported defined. There's a dictionary which translates the target name to the tool's specific MCU name.

If a project defines frdm-k20d50m as target, the proper mcu settings will be set for a tool.

The definitions are located [here](https://github.com/0xc0170/project_generator_definitions). They are pulled to a user directory. There are defined targets and mcu. If you want to add a new target or mcu, please send a pull request to the definitions repository.

## MCU

Each tool has specific definition for MCU. To be able to have one generic template, that definition needs to be defined by a user, if it's not already in the tool's definition file. There's a dictionary named MCU_def which contains all supported MCU.

Keep the name of the target the same as it is defined in the tool.

<a name='uVision'/>
### uVision

uVision MCU definitions are located in the file uvision_definitions.py.

<pre>
MCU_def = {
    'MK20DX128xxx5' : {
        'TargetOption' : {
            'Device' : 'MK20DX128xxx5',
            'Vendor' : 'Freescale Semiconductor',
            'Cpu'    : 'IRAM(0x1FFFE000-0x1FFFFFFF) IRAM2(0x20000000-0x20001FFF) IROM(0x0-0x1FFFF) IROM2(0x10000000-0x10007FFF) CLOCK(12000000) CPUTYPE("Cortex-M4") ELITTLE',
            'FlashDriverDll' : 'ULP2CM3(-O2510 -S0 -C0 -FO15 -FD20000000 -FC800 -FN2 -FF0MK_P128_50MHZ -FS00 -FL020000 -FF1MK_D32_50MHZ -FS110000000 -FL108000)',
            'DeviceId' : 6206,
            'SFDFile' : 'SFD\Freescale\Kinetis\MK20D5.sfr',
        }
    },
}
</pre>

There's target MK20DX128xxx5. The name comes from uVision. All attributes needs to be filled in , in order to get proper working target in the project file and the correct flash algorithms for the target.

How to get all this information for a new mcu? Create a new project in uVision, select your target, save the project. Then open the project in any text editor, and look for attributes inside TargetOption, as 'Device', 'Vendor', etc. Copy all those to the new created dictionary inside MCU_def.

Once you specified all needed information, test to build your project and check if the correct target is set in the uVision project.

<a name='IAR'/>
### IAR

IAR MCU definitions are located in the file iar_definitions.py.

<pre>
MCU_def = {
    'LPC1768' : {
        'OGChipSelectEditMenu' : {
            'state' : 'LPC1768  NXP LPC1768',
        },
        'OGCoreOrChip' : {
            'state' : '1'
        }
    }
}
</pre>

In the code above, LPC1768 is defined. To add a new target, create a new project in IAR, select your desired target, save the project. Then open the project in any text editor, and find the attribute OGChipSelectEditMenu. OGCoreOrChip should be set to 1, as Chip will be used. Be carefull with OGChipSelectEditMenu, it should be exact as in origin project. For instance, if there's a tab, use a tab character, not space. Otherwise, it won't be parsed correctly.

Once you specified all needed information, test to build your project and check if the correct target is set in the IAR project.

<a name='CoIDE'>
### CoIDE

CoIDE MCU definitions are located in the file coide_definitions.py.

<pre>
    'LPC1768' : {
        'Device' : {
            'manufacturerId' : 7,
             'manufacturerName' : 'NXP',
             'chipId' : 165,
             'chipName' : 'LPC1768',
        },
        'DebugOption' : {
            'defaultAlgorithm' : 'lpc17xx_512.elf',
        },
        'MemoryAreas' : {
            'IROM1' : {
                'size' : 0x00080000,
                'startValue' : 0x00000000,
            },
            'IRAM1' : {
                'size' : 0x00008000,
                'startValue' : 0x10000000,
            },
            'IROM2' : {
                'size' : 0x0,
                'startValue' : 0x0,
            },
            'IRAM2' : {
                'size' : 0x00008000,
                'startValue' : 0x2007C000,
            },
        }
    },
</pre>

LPC1768 MCU is defined above for CoIDE. To add a new target, create a new project in CoIDE, selec your target, save the project. Open the project file (.coproj) in the text editor, and search for all the information which is above. It's required to set the target properly. There is an information about ROM/RAM sizes, Flash algo used and Id numbers for the target.
