
# Overview:

Section 1:
* Add custom block
* Add block description to en_json for translation

Section 2:
* Add block to database
* In level builder, add new block to toolbox

Section 3:
* Add new API
* Add logic for new block


## Section 1: Add Custom Block

[[images/define block.png | height=300px]]

Standard parts of the block are as follows:
Help Url ‘’ - either an empty string or a link that is inserted that describes the block and provides additional information from the blockly website
Init: function (initializes the block)
this.setHSV (set the color of the block) attach link for info to read up on
this.setPreviousStatement(true) - indicates that the block will have a connector at the top
this.setNextStatement(true)-indicates the block will have a connector at the bottom
this.setIputsInline(true)-indicates the block will be inline and not multiple lines

### Generator
* Add a code generator to the pointTo block
   * This generates javascript code for the pointTo block (except from blockly documentation)

[[images/generator.png | height = 70px]]

Helpful Tip:  Use string interpolation over string concatenation when returning values. 
Helpful Tip:  Reference style guide for line breaks (https://github.com/code-dot-org/code-dot-org/blob/staging/STYLEGUIDE.md)


### Internationalization
* Add the string "point to" en_json (i18n).  
  * This string is used in msg.pointTo
  * This string can be translated into any language.  
[[images/en_json.png | height = 30px]]

## Section 2: Add Block to Toolbox
* Add pointTo block to the def toolbox method in artist.rb

[[images/category-actions.png | height = 100px]]

* Put pointTo block type in the actions category.

[[images/artist db.png | height = 30px]]
* This saves the new block in the database.

* Required: You will need permission to access level builder.

* Click on tool box (level builder side bar)
* Select category that has block type that was added in artist.rb
* Drag the block onto the work space and paste in the correct category (link to helpful tip)

[[ images/toolbox-category.png | height=300px ]]

* Click run (run is equivalent to save)
* Confirmation that blocks has been saved will be displayed.
* Click continue and page will automatically refresh.
* Check toolbox to see new block
* Drag block onto work space and test functionality.

Demo
[[images/add-new-blocks.gif]]

Helpful Tip
* If there is no space after the last block in the desired category, place block to the right of the last block.


## Section 3: Code generation
* Add API for pointTo block to api.js
* This API is called when the block is in use.  

[[ images/pointo-api.png | height = 60px ]]
* Figure a: PointTo API

