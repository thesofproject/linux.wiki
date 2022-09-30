before filing any issues related to ES8336, please see the documentation in https://thesofproject.github.io/latest/getting_started/intel_debug/suggestions.html#es8336-support

You also want to enable dynamic debug as suggested in https://thesofproject.github.io/latest/getting_started/intel_debug/suggestions.html#enable-dynamic-debug. The recommended configuration is to copy this file 
[sof-dyndbg.conf.txt](https://github.com/thesofproject/linux/files/9280442/sof-dyndbg.conf.txt)

Here is a summary (so far) of all components for this Linux Kernel tested for sof-essx8336 (from https://github.com/thesofproject/linux/issues/3336#issuecomment-1207200602)

Linux Kernel 5.19.0 + [10 Applied Commits] + New Topology files:
0) Linux Kernel 5.19.0 [commit 3d7cb6b] from "Linux Kernel Source Tree" [kernel/git/torvalds/linux.git]

Plus: 6 commits applied from "Linux-Next Integration Testing Tree" [kernel/git/next/linux-next.git]

1)  5e60f1c ASoC: Intel: sof_es8336: Fix GPIO quirks set via module option
2)  751e770 ASoC: Intel: sof_es8336: ignore GpioInt when looking for speaker/headset GPIO lines
3)  2ec8b08 ASoC: Intel: soc-acpi: Add entry for sof_es8336 in ADL match
4)  86b1959 ASoC: Intel: sof_es8336: add support for HDMI_In capture
5)  fae93e3 ASoC: Intel: sof_es8336: reset the num_links during probe
6)  2491366 ASoC: Intel: sof_es8336: remove hard-coded SSP selection

Plus: 4 commits applied from Pull Request (PR) #3798:

7)  e667d83 ASoC: Intel: fix sof_es8336 probe 
8)  718959c ASoC: SOF: add quirk to override topology mclk_id 
9)  502a706 ALSA: hda: intel-nhlt: add intel_nhlt_ssp_mclk_mask() 
10) 013290a ASoC: SOF: Intel: hda: override mclk_id after parsing NHLT SSP blob

In addition you need the patch ASoC: codecs: add suspend and resume for ES8316

For ES8326 these two patches are needed
5c69f11ce85d4 ASoC: codecs: es8326: change es8326_regmap_config to static
5c439937775d7 ASoC: codecs: add support for ES8326


The branch https://github.com/thesofproject/linux/tree/es8336-v5.19 provides a shortcut to all these commits.

The kernel configuration needs to include these two options
````
CONFIG_SND_SOC_INTEL_SOF_ES8336_MACH=m
CONFIG_SND_SOC_ES8316=m
````

Plus: New topology files added in /lib/firmware/intel/sof-tplg (link below)

[es8336_topologies_main.tar.gz](https://github.com/thesofproject/linux/files/9280208/es8336_topologies_main.tar.gz)
