The apps will have names that are easy to use for the client.

- Bar 
```javascript
{
  "size": {
   "width": "100%",
   "height": "86px"
 },
 "inlineCss": {
   "position": "fixed",
   "z-index": 2147483647,
   "background": "#FFFFFF",
   "box-shadow": "0 2px 8px 0 rgba(29,40,56,0.15)",
   "border-radius": "8px"
 },
 "position": {
   "type": "fixed-to-top-position",
   "payload": {
     "offset": {
       "left": 0,
       "top": 0
     }
   }
 }
}
```

- Bubble 
```javascript
{
  "size": {
   "width": "340px",
   "height": "191px"
 },
 "inlineCss": {
   "position": "fixed",
   "z-index": 2147483647,
   "background": "#FFFFFF",
   "box-shadow": "0 2px 8px 0 rgba(29,40,56,0.15)",
   "border-radius": "8px"
 },
 "position": {
   "type":"relative-to-element",
   "payload": {
     "relativeId": "lt-messenger-iframe",
     "floatType":"fixed",
     "offsetX": {
	"relationType": "RR",
	"value": 0
     },
     "offsetY": {
	"relationType": "BT",
	"value": 0
     }
  }
 }
}
```

- Modal 
```javascript
{
  "size": {
   "width": "460px",
   "height": "486px"
 },
 "inlineCss": {
   "position": "fixed",
   "transform": "translate(-50%, -50%)",
   "z-index": 2147483647,
   "background": "#FFFFFF",
   "box-shadow": "0 2px 8px 0 rgba(29,40,56,0.15)",
   "border-radius": "8px"
 },
 "position": {
   "type": "fixed-to-top-center",
   "payload": {
     "offset": {
       "left": 0,
       "top": 0
     }
   }
 }
}
```

- Panel 
```javascript
{
  "size": {
   "position": "fixed",
   "z-index": 2147483647,
   "width": "460px",
   "height": "660px"
 },
 "inlineCss": {
   "background": "#FFFFFF",
   "box-shadow": "0 2px 8px 0 rgba(29,40,56,0.15)",
   "border-radius": "8px"
 },
 "position": {
   "type":"relative-to-element",
   "payload": {
     "relativeId": "lt-messenger-iframe",
     "floatType":"fixed",
     "offsetX": {
	"relationType": "RL",
	"value": 0
     },
     "offsetY": {
	"relationType": "BB",
	"value": 0
     }
  }
 }
}
```

