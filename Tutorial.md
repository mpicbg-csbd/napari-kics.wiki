### Step 0: Preparation

Install KICS with `Plugins → Install/Uninstall Plugins…`, enter `KICS` into
the search field and install the plugin.

Activate KICS by `Plugins → napari-kics: Karyotype Widget`. The KICS panel
appears on the right side of napari.


### Step 1: Loading data

Start by loading the example karyotype image `File → Open Sample →
napari-kics: sample`.

![step-1-load][step-1-load]


### Step 2: Preprocessing and segementation

Adjust the threshold and blur until the highlighted (red) segmentation neatly
fits the chromosome outlines.

![step-2-preprocessing][step-2-preprocessing]


### Step 3: Labelling

Enter the genome size 3100 Mb and assign labels to each segmented area by clicking on `Label`.

![step-3-label][step-3-label]


### Step 4: Manual curation of labels

You may notice that some chromosomes are labelled with several labels. These
labels should be joined into one so all parts contribute to the same chromosome.

1. Use the pan & zoom tool (![magnifying glass][zoom] or press <kbd>5</kbd>) to locate
   defective labels.
2. Pick the numerical value of one of the labels with the picker tool (![pipette][picker] or press <kbd>4</kbd>) and transfer to the remaining fragments using the fill tool (![fill bucket][fill] or press <kbd>3</kbd>).
3. Generally, some defects may require using the paint brush (![paint brush][paint] or press <kbd>2</kbd>) or eraser (![eraser][erase] or press <kbd>1</kbd>) tool. Use them as required.
4. Repeat until all defects are fixed.

![step-4-label-curation][step-4-label-curation]


### Step 5: Noise removal

The sample image contains embedded text labels that should not be labelled. To
remove the corresponding labels efficiently, we scroll through the table to
identify the biggest of the undesired labels. 

*Hint: it can be useful the activate the checkbox `show selected` in
layer controls.*

Once we found it, we select all smaller labels in addition using
<kbd>⇧ Shift</kbd> + <kbd>Click</kbd>. Hitting <kbd>⌫ Backspace</kbd> removes
the labels from the image.

*Hint: the FAQ lists [another method for removing undesired labels](https://github.com/mpicbg-csbd/napari-kics/wiki/FAQ#how-to-remove-annotation-induced-labels-efficiently)*

![step-5-noise-removal][step-5-noise-removal]


### Step 6: Chromosome naming

The final step is to establish chromosome names for the labels and annotate the
image with the estimated sizes.

In our example this is as simple as clicking the button `Automatically guess
order`. The X and Y chromosome will receive names `23a` and `23b` which must
be manually corrected by double clicking on the name in the table and entering
`X` and `Y`, respectively.

The annotations can be adjusted for better readability in step 4 of the widget.
However, the settings have no effect on the SVG that is generated when saving.
See next step for more details.

![step-6-annotations][step-6-annotations]


### Step 7: Saving the results

The results can be saved by pressing the `Save` button at the bottom of the
widget. 

![step-7-saving-detail][step-7-saving-detail]

This will generated the following files in the specified folder:

| Filename            | Description                                         | Example (detail)
|:--------------------|:---------------------------------------------------:|:-----
| annotated.svg       | Original karyotype with overlayed annotations       | ![annotated][annotated]
| screenshot.png      | Screenshot of the viewer                            | ![screenshot][screenshot]
| params.csv          | List of parameters                                  | ![params][params]
| labelled_color.png  | Image of the labels in RGB colors                   | ![labelled_color][labelled_color]
| data.csv            | Table of estimates, chromosome names,               | ![data][data]
| thresholded.png     | Result of segmentation by threshold                 | ![thresholded][thresholded]
| labelled.tiff       | Labels stored as integer (image not visible in viewers) | ![labelled][labelled]
| inverted.png        | Gray-scale-transformed karyotype; possibly inverted | ![inverted][inverted]
| blurred.png         | Image after applying blur to `inverted.png`         | ![blurred][blurred]



[step-1-load]: https://user-images.githubusercontent.com/1200170/169974531-6b3ed3a1-dad2-42bb-90dc-d4955b230fe0.png "Step 1: loaded karyotype image"
[step-2-preprocessing]: https://user-images.githubusercontent.com/1200170/169974549-633de291-9949-415e-98cd-e7c1690996b9.png "Step 2: preprocessing (threshold & blur)"
[step-3-label]: https://user-images.githubusercontent.com/1200170/169974569-50afafb3-dded-4784-b585-d18eddc23d7f.png "Step 3: labelling"
[step-4-label-curation]: https://user-images.githubusercontent.com/1200170/169974588-bac07bbe-9192-4bd9-9fee-149f3ebf1e3a.gif "Step 4: manual curation of labels"
[step-5-noise-removal]: https://user-images.githubusercontent.com/1200170/169974650-3e14f883-38a6-469a-bc80-772bca71024f.gif "Step 5a: noise removal"
[step-6-annotations]: https://user-images.githubusercontent.com/1200170/169974698-b7210c4d-f54c-429d-bb92-fd204c1a6dad.png "Step 6: create annotations with size estimates"
[step-7-saving]: https://user-images.githubusercontent.com/1200170/169974713-0b9943bb-7e5f-4a37-886b-09adc1827258.png "Step 7: save results"
[step-7-saving-detail]: https://user-images.githubusercontent.com/1200170/169974727-98a42326-df13-45fc-8a02-92dfb0d8ea32.png "Step 7: save results"

[erase]:https://user-images.githubusercontent.com/1200170/169973488-807c2e93-e6d8-4924-8316-285c41f19f7b.svg
[fill]:https://user-images.githubusercontent.com/1200170/169973646-0cd03291-44cb-43e7-987e-829e8200b0a7.svg
[paint]: https://user-images.githubusercontent.com/1200170/169973829-ad1e0da4-57ba-4dc8-95e1-47f5b1989208.svg
[picker]: https://user-images.githubusercontent.com/1200170/169973843-856371bc-c7ba-4357-9159-0d9478291c2a.svg
[zoom]: https://user-images.githubusercontent.com/1200170/169973866-d867b38f-cbc0-4eb2-959d-70281919bbf8.svg
[blurred]: https://user-images.githubusercontent.com/1200170/169973973-f23bb3f3-2caf-4eda-acd5-bef22afdb83d.png
[inverted]: https://user-images.githubusercontent.com/1200170/169974022-ee46be89-cef5-463b-9998-2cac0198039e.png
[thresholded]: https://user-images.githubusercontent.com/1200170/169974109-051018ae-eb20-4ff3-a6d2-981926a96c69.png
[labelled_color]: https://user-images.githubusercontent.com/1200170/169974042-91cb7a32-42b8-4a2f-bfb9-2cf0f3189610.png
[labelled]: https://user-images.githubusercontent.com/1200170/169974052-81653ad8-9766-49f2-b75b-65b9afe51801.png
[screenshot]: https://user-images.githubusercontent.com/1200170/169974180-0903cdf0-c506-454b-bd8c-b8732ed2ab97.png
[annotated]: https://user-images.githubusercontent.com/1200170/169974201-fc111ce1-5003-4948-a17c-cf346f92210f.png
[params]: https://user-images.githubusercontent.com/1200170/169974233-6d1dd722-a4c3-4c32-900e-011513245160.png
[data]: https://user-images.githubusercontent.com/1200170/169974216-12ebaae6-b076-4132-a994-d08d5e925b85.png
