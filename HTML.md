### Fire logic after document loads
### Add CSS class to an element
```
<script>
document.addEventListener("DOMContentLoaded", function(event) {
  var value = document.getElementById("PassRate").innerHTML;
  if(value>85)
    document.getElementById('rag').className += ' rag_g';
});
</script>
```

