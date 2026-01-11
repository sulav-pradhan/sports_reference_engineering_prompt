# sports_reference_engineering_prompt

Engineering Prompt solution for sports reference internship

# Head-to-Head Win Records Matrix

This project is a coding solution for the Engineering Internship Prompt. It parses raw Win/Loss data from a JSON file and renders a symmetric Head-to-Head matrix table using JavaScript.

## My Approach

Looking at the JSON file and the given example table, I found that the win of one team is the loss of another team. Given this information realized I could use symmetric matrix for my solution, so iterating through the "upper triangular" data would be enough to populate the entire table.

To create the table, I first fetched the data from the file and sorted the teams alphabetically.

I then created a 2D array to separate the data processing from the rendering.

I did this so that there would be separate logic for data fetching, data processing, and DOM manipulation.

To optimize it, I used a nested loop. However, rather than going through all the elements, I started the inner loop from `i + 1`. Since filling `grid[0][1]` allows me to fill `grid[1][0]` simultaneously, I do not need to visit `grid[1][0]` later. In this way, I have optimized the program instead of filling the table up one by one.

Although we may not see a massive performance difference with this specific dataset size, calculating the data using this upper triangular approach allows us to complete the task in `O(N^2/2)` complexity instead of the standard `O(N^2)`.

## Final Output

I have populated the HTML table to render the data as shown in the picture below:

![Table Screenshot](./screenshot.png)

## How to Run

Because this solution uses the `fetch` API to read the JSON file, it must be run on a local server to avoid CORS errors.

1. **Clone the repository.**
2. **Start a local server.**
   - **VS Code:** Right-click `index.html` and select **"Open with Live Server"**.
3. The table will populate automatically.

## Technologies Used

- HTML5 / CSS3
- Vanilla JavaScript (ES6+)
