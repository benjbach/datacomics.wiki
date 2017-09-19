This site contains a list of comic design patterns. Each pattern is described by a name, a description and examples.

A print version for the cards is here (print double sided): https://drive.google.com/file/d/0B1zFhCjto4BXU1o2blFtbDBBVm8/view?usp=sharing

# Dialog Patterns

### Question and answer: 
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/Q%26A.png" width="30%" height="30%">

**Definition:** Start with a question, answer with visualization or eventual resolution. Question & answer could engage an audience and drop a hint of the contents that going to be shown in the comic. Usually, the question is unfamiliar or fallible to the reader, which, stimulates the reader's curiosity and motivate them to discover the facts.
**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-28%2019.09.14.png" width="35%" height="35%">


### Visualization build-up
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/Vis%20build.png" width="30%" height="30%">

**Definition:** Build-up visualization piecewise by explaining the visual encoding.Visualization build-up could be applied in versatile occasions. Generally, at the beginning of the comic, it build-up visualization piecewise by guiding the audience to interpret the visual encoding of the inscape,e.g.legend, key dimensions and visual symbols. 

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/111.jpg" width="60%" height="60%">

### Annotated Transition
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/Trans.png" width="30%" height="30%">

**Definition:** Transition highlights the transition between two states of a visualization or narrative pieces to present temporal changes, logical cohesion, a transformation between two data sets or camera movement.

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-28%2018.13.57.png" width="40%" height="40%">



### Multiple-explanations
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/Mult%20exp.png" width="30%" height="30%">

**Definition:** Multiple-explanations is especially for a visualization with multiple key points. Provides several explanations on the same visualization. In this case, data in visualization is not changing, and the same visualization could be placed in several panels but the visualization in each panel can change emphasis. It can be used to introduce different key in one visualisation and to represent the overall relationship between different points.

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-27%2021.58.57.png" width="60%" height="60%">


### Exposé
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/Expo.png" width="30%" height="30%">

**Definition:** Exposé is a narrate pattern that aims to introduce the background and engage viewers at the beginning. It starts with a narrative illustration, motivating story and data. To start with narrative background rather than data is inclined to attract audiences. 

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-27%2022.43.38.png" width="60%" height="60%">


### Flashback
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/Flashback.png" width="30%" height="30%">

**Definition:** Flash back refers to a previous panel by repetition or a specific visual means (e.g. arrow). By pointing back, on one hand, it could uncover a temporal change, causality or invoke comparison. On the other hand, it emphasizes the key points mentioned above and strengthens the impression.

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-27%2023.18.46.png" width="20%" height="20%">







# Temporal Patterns

### Temporal Sequence
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/Tempo.png" width="30%" height="30%">

**Definition:** Temporal change shows transitions in time by changing the visualization over time. This pattern indicates the “transition from time to time” in traditional comics by taking out key frames from a series of temporal data vizualizations. 

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-09-07%2015.33.34.png" width="40%" height="40%">

### Temporal Grid

<img src="https://github.com/benjbach/datacomics/blob/master/patterns/timegrid.png" width="30%" height="30%">

In a temporal grid, each panel shows data at a specific moment in time, e.g. an hour, a day, a month. Panels are laid out in a grid in way that a finer grained time unit (seconds, hours, days) goes horizontally, and and a coarser grained time unit goes vertically (days, weeks, years). A panel is placed at the intersection of both, the finer and coarser grained unit. This pattern is commonly used in information visualization to depict calendars.

### Temporal Nesting

<img src="https://github.com/benjbach/datacomics/blob/master/patterns/timenesting.png" width="30%" height="30%">

Temporal consists of panels depicting time spans of different length, e.g. one panel per year and individual panels for each important event in this year. In the temporal nesting panel, this hierarchy is visible in the panel layout: panels for the individual events are nested inside a larger panel showing the changes in the longer time span.  

### Time overlay

<img src="https://github.com/benjbach/datacomics/blob/master/patterns/timeoverlay.png" width="30%" height="30%">

A time overlay overlays smaller panel onto a larger one with a large visualization. Each of the smaller panels shows a different temporal state of the data, for the location in the panel. E.g. the large visualization might be a map, or a time-changing network, or a scatterplot. The smaller panels act like time-lenses, showing the data shown in the panels at different timepoints (e.g. one panel shows the underlying data at t1, another at t2). The larger panel provides the context for the smaller panels to act within.


### States

<img src="https://github.com/benjbach/datacomics/blob/master/patterns/states.png" width="30%" height="30%">

The state pattern is depicting a series of panels, connected in a network-fashion. Each panel is depicting the data set at a different time point, hence creating state-network. A state-network can show recurrent states as well as arbitrarily complex states in the data set. While the state-network is showing states within the data, panels provide the base for narration and explanation of each state. Linearity in the flow can be achieved through specific flow-marks (numbers, specific arrows) or a layout implying some linear reading order.


### Moments

<img src="https://github.com/benjbach/datacomics/blob/master/patterns/moments.png" width="30%" height="30%">

The moment pattern shows a set of panels, each showing the data at a different point in time. However, the tiled layout implies that the panels are not in temporal order. Moreover, any specific order can be applied, e.g. to group similar temporal states.

### Alternative-Tracks

<img src="https://github.com/benjbach/datacomics/blob/master/patterns/alternative-tracks.png" width="30%" height="30%">

This pattern uses a branching to show alternative tracks in an otherwise linear layout. Each of the tracks can show a different time or facet of the data. Both tracks can run in parallel, implying alternatives or complementary visualization.


# Causal Patterns

### Visualization Metaphor
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/metaphor.png" width="30%" height="30%">


**Definition:** Visualization metaphor explains a visualization metaphor in abstract terms (e.g. time curves, confluent graphs). The metaphor used should be objects or mechanisms in daily life or could easily be understood. As a commonly used expression in comics, metaphor increases interest and reduces the difficulty of comprehension. This is especially appropriate when the target reader may feel hard to get the point of what is being expressed, or need to be explained in lengthy explanation. In addition to being easy to understand, metaphor can also make the content easier to remember.

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-09-13%2018.03.18.png" width="40%" height="40%">

### Legend
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/legend.png" width="30%" height="30%">

**Definition:** Legend panel explains visual encodings for reference (e.g. legend for colour encoding) before explaining a complex visualisation. Legend panel is necessary when unfamiliar icons or various colours are used to present different meanings.

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-27%2023.23.48.png" width="40%" height="40%">






# Facetted Patterns

### Contrast
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/contrast.png" width="30%" height="30%">

**Definition:** Contrast is associated to flow. It compares two (or more) datasets, visualizations or data elements through split parallel or overlapping panels. By comparing, it could emphasis on quantity, disparity, growth, or position changes. Often, it is used to emphasize differences, as well as to perform similarly. It also reflects the objectivity of Data Comics.

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-09-07%2015.40.27.png" width="40%" height="40%">


### Alternatives
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/M%20a%20G.png" width="30%" height="30%">

**Definition:** Letting viewers Make-a-guess before revealing the fact aims to provoke thinking and interaction. It may provide alternatives for explanations or scenarios. The alternatives could be established by separate panels.

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-27%2022.47.56.png" width="30%" height="30%">



### Gradual reveal
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/Gra%20Rev.png" width="30%" height="30%">

**Definition:** Gradual reveal shows the result or conclusion first and then reveal the fact. This pattern is designed for engaging the audience to further read or speculate. 

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-25%2017.11.27.png" width="40%" height="40%">




### Percentage panel
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/perc.png" width="30%" height="30%">

**Definition:** Percentage panel is a visual pattern to present percentage. here, we see a panel as a bar chart, contents in illustration will be displayed in the panel with a size of the corresponding percentage. 

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-27%2023.41.11.png" width="40%" height="40%">



### Multiple Facets

<img src="https://github.com/benjbach/datacomics/blob/master/patterns/multiplefacets.png" width="30%" height="30%">

Panels in this pattern show different facets of the same data sets of alternatively different data sets. Panels are laid out without specific narrative order using a tiled or grid layout. Again, this pattern is commonly found in infographics. In data comics, it can invite a reader to explore. Multiple facets can also be placed into a single linear layout, like pieces in an exhibition.


# Granular Patterns

### Overview & Detail

<img src="https://raw.githubusercontent.com/benjbach/datacomics/master/patterns/TheLargerPicture.png" width="30%" height="30%">

**Definition:** This pattern starts with a potentially complex and detailed visualization in a single panel (_overview panel_). Consequent panels (_detail panels_) will refer to this visualization and explain details important for the story. 

**Examples:** If the visualization is complex, it may require a larger panel and potentially can span an entire page (see [Monoframe](#monoframe)). 

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-25%2016.57.28.png" width="35%" height="35%">

### The Larger Picture: 
<img src="https://raw.githubusercontent.com/benjbach/datacomics/master/patterns/OverviewAndDetail.png" width="30%" height="30%">

**Definition:** This pattern consists of a panel that sums up details explained in earlier panels. For example, it can show the entire data set in a single picture while the previous panels have been showing individual facets of the data. This pattern can be seen as the inverse of [Overview & Detail](#overview&detail). Furthermore, it can provoke new thoughts and offer viewers with space to explore freely. This pattern particularly works when many details or complex relations being depicted previously.  
**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-25%2017.11.27.png" width="35%" height="35%">



### Zoom
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/zoom.png" width="30%" height="30%">

**Definition:** Continuously zoom into or out of a visualization to disaggregating or aggregating data (e.g. large network). Zoom provides a possibility of showing a transition between overview and detail in limited space.  

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-27%2021.57.38.png" width="40%" height="40%">


### Cut-out

<img src="https://github.com/benjbach/datacomics/blob/master/patterns/cutout.png" width="30%" height="30%">

The cut-out pattern relates two panels, the one showing a detail from the other. The cut-out pattern can be used in a cascading way, either in a strict linear layout or in a more open layout, e.g. a network layout.


### Cut-out

<img src="https://github.com/benjbach/datacomics/blob/master/patterns/lens.png" width="30%" height="30%">

In this pattern, one panel is placed ''on top of'' the other panel, acting like an optical lens and magnifying the content in the underlying panel.




# Spatial Patterns

### Walkthrough
<img src="https://github.com/benjbach/datacomics/blob/master/patterns/walkthrough.png" width="30%" height="30%">

**Definition:** Walkthrough is similar with exploration, basing on an infographic with multiple data points. Nevertheless, unlike the exploration, walkthrough superimposes a narrative sequence. This pattern is mostly applied on demonstrating space distribution and location change. 

**Examples:**

<img src="https://github.com/benjbach/datacomics/blob/master/example/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202017-07-27%2023.44.31.png" width="40%" height="40%">

## Polyptych

### Walkthrough

<img src="https://github.com/benjbach/datacomics/blob/master/patterns/polyptych.png" width="30%" height="30%">

A polyptych describes a set of multiple panels, that share the view into the same world, like a set of windows. The background of all the panels creates a consistent space. This pattern can be used in order to show explanations onto different parts of a larger visualization, e.g. a time series, a network, a map.

### Space-annotation

<img src="https://github.com/benjbach/datacomics/blob/master/patterns/spaceannotation.png" width="30%" height="30%">

A space annotation is one (or several) panels, related to elements in another panel while providing information/explanation about these elements. Elements can be points in a scatterplot, lines in a line-chart, nodes in a node-link diagram, etc.


