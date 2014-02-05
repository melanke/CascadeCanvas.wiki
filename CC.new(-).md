### Element CC.new( String specs [, Obj opts ] );
With a String param that represents the specification and an optional Object param that represents the constructor param, returns the new [[Element]].
The specification may contain many classes and an id, separated by space, eg.: "ClassName1 ClassName2 #IdName".
The options is an object with information to pass to constructor, the [[Element]] constructor already accept ```x, y, w, h, angle, anchor, flip, hidden, zIndex, fixedOnScreen``` attributes to be set to the element

//TODO