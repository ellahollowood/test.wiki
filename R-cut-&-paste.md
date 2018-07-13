# Useful code 
### Set up
```
setwd("~/Documents/Tools/RStudio/folder_names”)
library(tidyverse)
dataset <- read.csv("~Documents/Tools/RStudio/subfolders/filename.csv")
```

### Viz with a ggplot
```
plot1 <- ggplot(dataset) + 
	 viz_function(aes(x = variable,
			 y = variable,
			 group = variable,
                         size = variable,
                         fill = variable) +
         expand_limits(x  = c(min, max) , y = c(min, max)) +
         scale_y_continuous(breaks = ...) +
         geom_abline(linetype = …, size = …) +
         labs(title = "...", x = "...", y = "...") +
         theme() +
         ggsave("plot1.filetype")
```

### Rotate labels 45 degrees
```	
theme(axis.text.x=element_text(angle=45))
```

### Specify order in a legend
First create a factor:
```	
dataset$newcolumn <- factor(dataset$column,  levels = c(“item1”, “item2”) , ordered = TRUE)
```	
...Then in ggplot() aesthetic mappings, use this new column, rather than the pre-existing one.
