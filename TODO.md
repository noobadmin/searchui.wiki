## Priorities

1. [x] simple view with DOI/institute/cropped title/description/link to DOI
   - title cropped to 1 line with tooltip
   - description (2 lines)
   - relevency score (number)
2. [x] homepage with search bar + search bar in top bar
3. [x] display number of results (50+ if limit reached)
4. [x] remove/adjust filters
   - remove title/text fields
   - type: proposal/publication
5. [x] techniques simple drop-down
6. [x] make limit (number of results to fetch) configurable
7. [x] range filter: min/max/unit
8. [x] homepage content
9. [x] transfer repo to `panosc-eu` org

## Next

- [x] continuous deployment to GitHub Pages => https://data.panosc.eu
- [x] way to provide feedback
- [x] review filter groups feature (simplify code if no grouping is needed for now)
- [x] generate list of facilities dynamically on homepage
- [x] minor design adjustments (max page width, spaces around min/max/unit fields, smaller font size for filter fields, footer, ExPaNDS logo, etc.)
- [x] suggested searches on homepage (text field placeholder + links under text field)
- [x] show institute in simple view
- [ ] expandable detailed view:
  - [x] full title and description
  - [x] expanding/collapsing one item expands/collapses all items (while maintaining scrolling position)
  - [ ] datasets matching the filters (make it clear that there may be more)
  - [x] members
- [x] fancy scoring indicator
- [ ] improve UX of filters UI on mobile (button to apply filters instead of debounce)
- [ ] techniques auto-complete drop-down
- [ ] release date filter
- [ ] privacy statement
- [ ] track queries so we know what people search for? (in back-end?)
- [ ] debug query URL/params at the bottom
- [x] let user adjust limit
- [ ] feature testing with React Testing Library
- [ ] feedback from Andy: "It would be great to have the results numbered per entry"
- [ ] feedback from Andy: links to facilities on homepage should go to their respective data portals

## Ideas/long term

- Filter by facility
- Domain-specific portals
- Contextualisation of the UI to get more relevant search filers (user choice? automatic based on technique?)
- Include filters in scoring (e.g. param filter matching 1/1000 datasets in a document vs 1000/1000 datasets in another)
- Dataset search with required institute filter
