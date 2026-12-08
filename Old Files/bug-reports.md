---
title: Bug Reports
---

1. [ ] You need a way to close a sidebar like "history" with a little X
2. [ ] If you are in a folder and click the add button it should create a file in that folder, not outside it
3. [ ] No way to stop sorting by name… love the feature though!
4. [ ] To select the document title text, the space you have to the right and left of the text is very small. Can you widen it slightly?

| Hi there friend | Another bit of content |
|---|---|
| a | asdf |
| sadf | sadf |
|  |  |

```r
library(ggplot2)

ggplot(mpg, aes(x = displ, y = hwy)) +
  geom_point(aes(color = class, size = cyl), alpha = 0.7) +
  geom_smooth(method = "lm", se = FALSE, color = "red") +
  labs(
    title = "Engine Size vs. Highway Fuel Efficiency",
    x = "Engine Displacement (Liters)",
    y = "Highway MPG"
  ) +
  theme_minimal()
```
