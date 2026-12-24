usefull link for feature description: https://people.cs.gmu.edu/~tr-admin/papers/GMU-CS-TR-2012-5.pdf#page=15

# Preliminary analysis of the dataset:  

   - `count_box_overlap` is zero in 99.96% of the samples. Although 44 of the 45 PDFs with nonzero values are benign, the feature is likely to have little impact on overall classification performance. Remove it.

   - `filename` identifies individual PDFs. A model could memorize these identifiers during training, but they are unlikely to help it classify previously unseen PDFs. Remove it.

   - `count_font` counts font markers in the PDF.
   - `count_font_obs` counts obfuscated font markers.  

   An obfuscated marker is written in a less recognizable form that a PDF reader can still interpret. These features count markers, not distinct fonts.
   Attackers may use obfuscation to conceal suspicious elements and hinder detection by systems relying on static analysis.
   Keeping both features lets us investigate whether obfuscation provides additional information about the class beyond the marker count alone. Obfuscation by itself does not prove that a PDF is malicious.
   The same naming convention applies to the features `count_js`, `count_javascript`, `count_action`, `count_acroform`, `count_page` and `count_objstm`. Each has a corresponding `_obs` feature.  

   - `count_js` counts occurrences of `/JS`, the key whose value contains or references the script.
   - `count_javascript` counts occurrences of `/JavaScript`, which identifies the action type in a JavaScript action dictionary.
   - `count_js_obs` and `count_javascript_obs` count obfuscated occurrences of the respective markers.

   A single JavaScript action can contain both markers, so adding their counts does not tell us how many distinct scripts a PDF contains.
   PDFs can use JavaScript to validate form entries, calculate totals or manage interactive elements. Malicious PDFs can also use JavaScript. These counts may help a classifier distinguish between the two classes when combined with other structural features, but the presence of JavaScript alone does not establish that a PDF is malicious.


   - Features with the prefix `author` describe the person or organization credited  with writing the document.
   - Features with the prefix `creator` describe the application used to create the original document (e.g Microsoft Word).
   - Features with the prefix`producer` describe the software that generated the PDF file (e.g Adobe PDF Library).

Suppose Mario Rossi writes a report in Microsoft Word and exports it using a tool based on Adobe PDF Library. Word may fill in the author field automatically using the name in his user profile. The creator identifies the application he used to write the report, while the producer identifies the software that converted it to PDF. A single application can perform both roles.

The dataset records numerical properties of these fields. For example:
- `author_len` measures the length of the author field .
- `creator_uc` counts uppercase letters in the creator field.
- `producer_num` counts digits in the producer field.  

These features may help a classifier recognize patterns in how PDFs were generated. Because metadata can be missing or edited, it cannot establish who actually wrote a document or whether it is malicious.

- The `pos_*` features describe the normalized positions of specific markers within the PDF file.  

For example, `pos_image_min` indicates where the first image marker occurs in the file, regardless of where the image appears on the page.

Valid positions range from 0 (the beginning of the file) to 1 (the end). A lot of those features present the value `-1` many times. We decided to interpret `-1` as a special value indicating that no marker position is available. For example, if no image markers are detected, their minimum, average and maximum positions are undefined. We keep `-1` because missing markers or unavailable positions may help distinguish malicious PDFs from benign ones.

### Models to be used and evaluation procedure

Nested cross-validation and final cross-validation on the entire dataset to train the best model with the best configuration of hyperparameters.

- Decision tree
- Random forest
- KNN
- SVM

### Why we use the F2-score

We treat malicious PDFs as the positive class (1) and benign PDFs as the negative class (0). We prioritize minimizing **false negatives** because a malicious PDF classified as benign could pass through the detector undetected.

We therefore use the **F2-score** as our primary metric for hyperparameter tuning and model selection. It gives more weight to recall (so more weight to minimazing false negatives) than to precision while still penalizing false positives.
