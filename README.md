# Movie Graph

A knowledge graph data visualization for your Letterboxd movie reviews and diary history. See how your tags reveal connections between movies you might not have noticed. Compare your Letterboxd diary against known movie databases to see genre, actor, and other parameter patterns.

Designed by Letterboxd user PurrfectPear.

## Using it

Open `index.html` in a browser. Chrome or Edge is recommended, because linking a CSV and saving tags back to it rely on file access that Safari and Firefox do not offer.

The page opens with PurrfectPear's diary as sample data. To see your own, export your data from Letterboxd, unzip it, choose **Load CSV** and pick `diary.csv`. Everything stays in your browser; nothing is uploaded.

## Files

- `index.html`: the whole app in one file.
- `movie-graph-archive-tmdb-0.js` to `-5.js`: the film list behind Archival Mode, 1,083,989 films from The Movie Database (TMDB) as of 10 December 2026. Keep them next to `index.html`. The first file holds the best-known films and loads first; phones load the first two only.
- `movie-graph-archive.js`: the earlier, smaller list (American films from Wikipedia). The app falls back to it when the TMDB files are missing.
- `OFL.txt`: licence for the typeface.

## Credits

- Typeface: Hanken Grotesk, © The Hanken Grotesk Project Authors, SIL Open Font License 1.1 (`OFL.txt`).
- Graph layout: [D3](https://d3js.org), © Mike Bostock, ISC License.
- Archival Mode data: [The Movie Database (TMDB)](https://www.themoviedb.org). Titles, years, genres, ratings, cast and directors in the `movie-graph-archive-tmdb-*.js` files were collected through the TMDB API for this non-commercial, educational project. They remain TMDB's data and are not covered by an open licence. This product uses the TMDB API but is not endorsed or certified by TMDB.
- Fallback Archival Mode data: American films listed on Wikipedia, 1900 to 2023, via [prust/wikipedia-movie-data](https://github.com/prust/wikipedia-movie-data). Licensed CC BY-SA.
- Poster images for the sample diary are loaded from Letterboxd and are not stored in this repository.
- Optional poster and cast lookups use the TMDB API with your own key.
