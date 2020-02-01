# Search methods:
Multiple search fields are combined together to find the intersection of the bibtex entries. If the value(s) being searched are not in a bibtex entry then it is hidden from view.

We define a search field with the class `bibtex_search`. Add options with values to be searched. The values are interpreted using regular expressions i.e., `Multi-robot|multirobot|soccer` finds the OR of the three strings. Regular expressions can only find the combination of bibtex entries rather than their intersection.
```html
<select class="bibtex_search">
  <option value="">Search Topic</option>
  <!-- Add topic values here -->
  <option value="Robot Soccer">Robot Soccer</option>
  <option value="Multi-robot|multirobot|soccer">Multirobot Systems</option>
  <option value="Best Paper Award">Best Paper Award</option>
</select>
```

## Generate Search Options
Adding the class `bibtex_generate_author` will generate the author list within the select tags. The `extra` attribute defines that it will only be the first authors (can be removed for all authors). The `search` attribute defines that this search will only check the bibtex field `author` (results in a quicker search). The `search` can be changed to any field in the bibtex entries.
```html
<select class="bibtex_search bibtex_generate_author" extra="first" search="author">
  <option value="">Search First Author</option>
</select>
```
Any bibtex field can be used to generate lists. Also the information is gathered from the bibtex entries displayed (hidden or visible) on the webpage and not the information found in the bibtex file. This is critical because if you do not put the information into the template then you will not be able to generate the list for that entry name.
```html
<select class="bibtex_search bibtex_generate_{bibtex entry name}" search="{bibtex entry name}">
  <option value="">Search {bibtex entry name}</option>
</select>
```

## Search bar
Adding the `bibtex_search` class to an input tag allows the user to search anything. The values are split up by spaces and then each is interpreted as a regular expressions.
```html
<input type="text" class="bibtex_search" id="searchbar" placeholder="Search publications">
```

`TODO: Fill out details on using the search bar`

## Hide information
If there is a bibtex entry value that should not be searched then add the class `noread`.
```html
<span class="bibtexraw noread"></span>
```