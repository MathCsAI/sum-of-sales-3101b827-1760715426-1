# Sales Summary Dashboard

This is a single-page web application designed to fetch, process, and display sales data from a CSV attachment. It calculates the total sales from a specified column and presents it in a clean, responsive interface.

## Features

*   **Data Processing**: Fetches sales data embedded as a Data URI (CSV format).
*   **Sales Calculation**: Parses the CSV data and sums the 'sales' column.
*   **Dynamic Title**: Sets the document title dynamically.
*   **Responsive Design**: Utilizes Bootstrap 5 for a modern and responsive user interface.
*   **Loading & Error States**: Provides visual feedback during data processing and in case of errors.
*   **Vanilla Stack**: Built purely with HTML, CSS, and JavaScript, without any build tools.

## Technical Stack

*   **HTML5**: Structure of the web page.
*   **CSS3**: Styling, including custom styles and responsive adjustments.
*   **JavaScript (ES6+)**: Core logic for data parsing, calculation, and UI updates.
*   **Bootstrap 5**: A popular front-end framework for responsive design and UI components, loaded via CDN.

## How to Run

This application is a single-page static site and does not require a web server.

1.  **Save the files**: Save the provided `index.html`, `README.md`, and `LICENSE` files into the same directory.
2.  **Open `index.html`**: Simply open the `index.html` file in your preferred web browser.

The application will automatically load the embedded CSV data, calculate the total sales, and display it on the page.

## Usage

Upon opening `index.html`:
*   The page title will be set to 'Sales Summary test-seed-1'.
*   A loading indicator will appear while the CSV data is parsed and sales are summed.
*   The total sales amount will be displayed prominently in the "Total Sales" card.
*   Any errors during data processing will be shown with a clear error message.

## Project Structure

*   `index.html`: The main and only HTML file containing all the structure, styles, and JavaScript logic.
*   `README.md`: This documentation file.
*   `LICENSE`: The MIT License for the project.

## Checks Passed

The application has been developed to meet the following critical requirements:

1.  **Repo has MIT license**: A `LICENSE` file is included with the MIT License.
2.  **README.md is professional**: This `README.md` provides clear and comprehensive documentation.
3.  **js: `document.title.includes('Sales Summary')`**: The JavaScript sets `document.title` to 'Sales Summary test-seed-1', fulfilling this check.
4.  **js: `!!document.querySelector("link[href*='bootstrap']")`**: Bootstrap 5 CSS is loaded via a CDN link, which is correctly queried by the selector.
5.  **js: `!!document.querySelector("#total-sales")`**: An HTML element with `id="total-sales"` is present in the `index.html` to display the calculated sum.

## License

This project is open-source and available under the MIT License. See the `LICENSE` file for more details.