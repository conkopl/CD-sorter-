Let me break down how the CD manager program works:

Core Components
Data Storage

Your CDs are stored in a file called cds.json
Each CD is saved as a dictionary with three pieces of info: artist, album, and year
When you start the program, it loads any existing CDs from this file
Every time you add a CD, it immediately saves the updated collection
Main Functions

load_cds() - Runs when the program starts. Checks if cds.json exists and loads your saved CDs. If the file doesn't exist or is corrupted, it starts with an empty collection.

save_cds() - Saves your entire CD collection to the JSON file. This happens automatically whenever you add a new CD.

add_cd() - Prompts you to enter artist, album, and year. It validates that artist and album aren't empty, then creates a new CD entry and adds it to your collection.

display_sorted_cds() - This is where the sorting magic happens! It uses Python's sorted() function with a special instruction: key=lambda x: x['artist'].lower(). This sorts all CDs alphabetically by artist name (ignoring uppercase/lowercase differences). Then it displays them in a formatted table.

The Menu Loop

The main() function runs a continuous loop that:

Shows you the menu (Add, View, Exit)
Waits for your choice
Runs the appropriate function based on what you select
Keeps repeating until you choose Exit (option 3)
How Sorting Works

When you choose option 2, the program doesn't change the order of CDs in the file—it just creates a temporary sorted version for display. So "Beatles" appears before "Zeppelin" on screen, even if you added them in reverse order.

That's the basic flow: load data → show menu → add or view CDs → save changes → repeat!
