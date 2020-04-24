
<div dir="rtl">
برای شروع پوشه> 
 **rcnn-test **و **colabnotebookssave** > را به درایو ریپازیتوری کولب اضاف می کنیم<br/>
خط 2199 را از کدmodel.py باید تغییر داد
<br/>
`self.keras_model.metrics_tensors.append(loss)`
تغییر به<br/>
`self.keras_model.add_metric(loss, name)`
<br/>
requirements باید جایگزین requirements شود 
<br/>
https://drive.google.com/file/d/1gqS6_kvf-O8EpvfLZOiZU-3bOMyolgf8/view?usp=sharing
</div >
