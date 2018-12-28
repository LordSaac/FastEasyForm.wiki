```
 Row(ROW_MULTIPLE_CHECK_LIST){

            title = "Menu" // Add title

            for (i in 1..10) {
                options.add(Select(i.toString() + ") System control for automatic fireball")) // Simple list
            }

            colorBackgroundToolbar = ContextCompat.getColor(applicationContext, R.color.colorPrimary) // // Add color in the toolbar (OPTIONAL but RECOMENDABLE)

        }
```