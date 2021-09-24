## custom select with search box : 

1.  you just need css (custom-select.css) and js (custom-select.js) files to your document 

`<style rel="stylesheet" type="text/css" href="custom-select.css"></style>`


`<script src="custom-select.js"></script>`

2.  add this html tags to your html doc


            <div class="custom-select" title="انتخاب شهر ..." data-search-box='true'>
                <select>
                    <option value="1">قم</option>
                    <option value="2">مشهد</option>
                    <option value="3">...</option>
                </select>
            </div>


points : 
* class '**custom-select**' is required
* **title** is required
* **data-search-box** is required and give to value (true or false)
* **value** for options is required

 enable search box :

`<div class="custom-select" title="انتخاب شهر ..." data-search-box='true'>`


disable search box : 

`<div class="custom-select" title="انتخاب شهر ..." data-search-box='false'>`

you can also add selected to your options :

            <div class="custom-select" title="انتخاب شهر ..." data-search-box='true'>
                <select>
                    <option value="1" **selected** >قم</option>
                    <option value="2">مشهد</option>
                    <option value="3">...</option>
                </select>
            </div>
        </div>
