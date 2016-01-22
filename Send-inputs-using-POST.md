# Send inputs from front-end web to the game
- You can send certain input to the game using POST requests. 
- You need to create a JSON object in this format:
```
{"Cmd": <Some string command>, "Arg": <Some string argument>}
```
- POST the JSON object to **/input**
- **It is NOT case sensitive**

# Input reference
<table>
 <tr><td>"Cmd"</td><td>"Arg"</td><td>Effect</td></tr>
 <tr>
    <td>"Radio"</td>
    <td>"0" / "1"</td>
    <td>Previous radio station / Next radio station</td>
</table>
