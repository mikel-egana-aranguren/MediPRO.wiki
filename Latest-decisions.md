
A) eliminate the clousure axiomes   (in order to eliminate the disjunctions) 

```
actual
Stomach hasAnatomicalPart  some body of stomach 
Stomach hasAnatomicalPart  some fundus 
Stomach hasAnatomicalPart  some antrum              
Stomach hasAnatomicalPart  some pylorus 
Stomach hasAnatomicalPart  only some (body of stomach OR fundus OR antrum OR pylorus) 
```
new 

```
Stomach hasAnatomicalPart  some body of stomach 
Stomach hasAnatomicalPart  some fundus 
Stomach hasAnatomicalPart  some antrum              
Stomach hasAnatomicalPart  some pylorus 
```

B) beeing able to reason with isPart without using inverse relation
 
```
 -> add  for every hasAnatomicalPart  an isAnatomicalPart  axiom for the corresponding class ?
```

Actual 

```
Stomach hasAnatomicalPart  some body of stomach 
Stomach hasAnatomicalPart  some fundus 
Stomach hasAnatomicalPart  some antrum              
Stomach hasAnatomicalPart  some pylorus 
```  

new 

```
Stomach hasAnatomicalPart  some body of stomach 
Stomach hasAnatomicalPart  some fundus 
Stomach hasAnatomicalPart  some antrum              
Stomach hasAnatomicalPart  some pylorus 

body of stomach isAnatomicalPart some Stomach
fundus  isAnatomicalPart some Stomach 
antrum  isAnatomicalPart some Stomach 
pylorus  isAnatomicalPart some Stomach    
```
       

C) solve the problem entire vs part trough  introducing isAffectingEntire  ( as subproperty of  isAffecting) and keep stomach for the concept of entire stomach

```
Stomach hasAnatomicalPart  some body of stomach 
Stomach hasAnatomicalPart  some fundus 
Stomach hasAnatomicalPart  some antrum              
Stomach hasAnatomicalPart  some pylorus 

Pangastritis           IsAffectigEntire     some Stomach
Antral_Gastrititis    isAffectinhg          some Antrum 
```


D) Refactor the actual long text IRI with an ID number and use the French name or EN name label for the class names
