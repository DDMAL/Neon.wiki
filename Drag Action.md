# Drag Action Algorithm

The process for handling drag actions depends on the element. There are
three cases: staff, clef, and other.

If a staff is dragged, the position of the staff bounding box is changed.
The MEI file is then sorted so the staves appear in the correct order.

If a clef is dragged, the line is updated (if applicable) and the clef pitch
algorithm is run.

In the case of any other element, it is handled generically based on the
features the element class has. It follows the flowchart below where "bbox"
stands for "bounding box".

![Generic drag flowchart](images/Drag-Flowchart.svg)
