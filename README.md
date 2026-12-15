# RENE Web · Patient portal

**Diego Pachajoa · Universidad del Cauca · Colombia · 2022**  
PHP · MySQL · HTML · CSS Flexbox

RENE Web was a seven-person university project exploring how patients and staff at Colombian health insurers could use a shared portal for renal health records. Two questions guided my web work. How should patients record a day’s meals? How should one sign-in form take different users to the right menu?

[View the two-page portfolio](RENE_Web_Portfolio.pdf) · [Read the original code excerpts](Code.md)

## My contribution

I built the meal-entry interface, connected sign-in to MySQL and implemented navigation based on account type. I also worked on the patient menu, the medical assistance and RENE for Women modules, and the connection between the database and the reporting screens.

The screenshots come from our team's original project report. They preserve the Spanish interface as it appeared during development. The full system also included hardware and database work by other team members.

## Entering a day’s meals

![Original meal entry page with a column for breakfast, lunch and dinner](meals.png)

I used one row for the three meals and a separate column of selectors for each meal. The original [layout stylesheet](flex3.css) defines the nested Flexbox containers. The [form styles](flex.css) set the section headings and spacing.

The screenshot shows the first version, with five choices and a save button for each meal. Another version in the archive uses three choices per meal and one submission for the day. [Compare the two versions](Code.md#meal-entry).

## Signing in

| Shared sign-in form | Patient menu |
| --- | --- |
| ![Identification and password fields](login.png) | ![Patient menu with shortcuts and news](patient-menu.png) |

The account type comes from MySQL. PHP keeps it in the session alongside the user ID and name. The sign-in handler then routes the user to the appropriate menu. [View the routing code](Code.md#sign-in).

## Other screens from the team project

<details>
<summary>Report selection and RENE for Women</summary>

### Reports

The patient can choose between food intake and vital signs.

![Report options from the original patient portal](reports.png)

### RENE for Women

The form groups measurement fields on the left and a city selector for finding a professional on the right.

![Original blank RENE for Women form](women.png)
</details>

## About this archive

This is a portfolio selection from an academic prototype. It contains five original screenshots, two original CSS files and selected source excerpts. The database, connection settings, personal records and device firmware are excluded. The repository is intended for code and design review only.
