### Gsp Tags
=============
* `md:report` - Anything enclosed in this tag is wrapped by the standard layout of the application
```jsp
%{-- test.gsp --}%
<md:report>
    I am the body of the page!
</md:report>
```
* `md:cgButton` - Creates a button wrapped in proper Bootstrap control group tags
```jsp
%{-- test.gsp --}%
<md:cgButton >Create</md:report>

%{-- is short for --}%
<div class="control-group">
    <div class="controls">
        <button class="btn" type="submit">
            <i class="icon-edit"></i> Create
        </button>
    </div>
</div>
```