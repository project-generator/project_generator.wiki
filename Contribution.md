<a name='Contribution'/>
Each tool has specific definition for MCU. To be able to have one generic template, that definition needs to be defined by a user, if it's not already in the tool's definition file. There's a dictionary named MCU_def which contains all supported MCU.

<a name='uVision'/>
uVision MCU definitions are located in the file uvision_mcu_definitions.py.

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
IAR MCU definitions are located in the file iar_mcu_definitions.py.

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

In the code above, LPC1768 is defined. To add a new target, create a new project in IAR, select your desired target, save the project. Then open the project in any text editor, and find the attribute OGChipSelectEditMenu. OGCoreOrChip should be set to 1, as Chip will be used. Be carefull with OGChipSelectEditMenu, it should be exact as in origin project. For instance, if there's a tab, use a tab character, not space. It won't be parsed correctly then.

Once you specified all needed information, test to build your project and check if the correct target is set in the IAR project.
