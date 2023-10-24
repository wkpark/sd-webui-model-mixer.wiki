Recently, [Supermerger](https://github.com/hako-mikan/sd-webui-supermerger) support [Adjust (fine tune) merge](https://github.com/hako-mikan/sd-webui-supermerger/commit/ba4aa40dfb088f85e6c77542815df0c59baadb17)
I've contributed its UI and also adapted it to Model Mixer.

## new finetune (CD-Tuner style compatible)
![image](https://github.com/wkpark/sd-webui-model-mixer/assets/232347/0f2c21dd-9c8c-4703-bd91-ab8ed76894df)

The Adjust UI is simple enough. you can control it's 7-values, IN, OUT, OUT2, Contrast, Brightness, COL1, COL2, COL3 by slider easily.

after all merging is done, the Adjust (fine tune) is applied at the last stage.

See also the details of Adjust at [Supermerger](https://github.com/hako-mikan/sd-webui-supermerger) document https://github.com/hako-mikan/sd-webui-supermerger/blob/main/elemental_en.md#adjust

See also https://github.com/hako-mikan/sd-webui-cd-tuner made by supermerger's author

## old finetune

![image](https://github.com/wkpark/sd-webui-model-mixer/assets/232347/147ade55-66b1-49aa-99c6-905988a602f9)

old finetune could be activated by setting "Settings->Model-Mixer" `Use old adjust method`
- old finetune is not compatible with cd-tuner