This is a temporary bucket to record code patterns that become clear as I learn GluJS. Later these can be copied into a Glu Wiki or into a jsduck guide section in the API.

**Listening for property changes**

	searchText : '',

	// This will fire when the searchText property value changes
	onSearchTextChanged : function(newValue, oldValue, obj){
		console.log('text changed in onSearchTextChanged', arguments)
	},

	// Or, you can use a Reactor like this which give the option of
        // listening to multiple property changes and having just one action function
        // See the Guide for more on that 
        when_the_user_enters_search_text_then_filter_grid : {
           on : ['searchTextChanged'],
           action : function(){
               console.log('text changed in reactor', arguments)
           }
        }
