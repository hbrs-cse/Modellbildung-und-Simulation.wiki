Welcome to the Modellbildung-und-Simulation wiki!

# Style Guide <br>
The Style Guide for the book can be found here: <br><br>
[Style Guide](https://docs.google.com/document/d/1ibEsHCpuHY3PeX_AvFbtcdYTDdpyqhWJ8UoaVL1uRn0/edit?usp=sharing) <br><br>
Its not finished, but there are some important infos already. <br> <br>
 
Was ist das Ziel? Wo wollen wir hin?<br>
Schriften & Fonts	<br>
Farben	<br>	
Einbinden von Eigen- und Fremdmaterial<br>	
Textquellen	<br>
Bilder	<br>
Fremde Bilder	<br>
Eigene Abbildungen und Bilder	<br>
Videos	<br>
Rechtliches zum Einbinden von Fremdmaterial	<br>
Referenzen innerhalb des Buchs	<br>
Sprachliche Besonderheiten	<br>
Sprache	<br>
Gendergerechte Sprache	<br>
Abkürzungen	<br>
Schreibkonventionen<br>

# Informationen zum Urheberrecht <br>

The Sheet for information concerning copyright can be found [here](https://github.com/joergbrech/Modellbildung-und-Simulation/files/8040574/Informationen.zum.Urheberrecht.pdf).  <br>

# The ONE Spreadsheet to rule <br>

The famous Spreadsheet for the overall overview is [here](https://docs.google.com/spreadsheets/d/1VzA6rIrLjV0GJee_7CQShjTJ-w86xugP6vsIzDmNSGs/edit?usp=sharing). <br>


# File-naming conventions

 - Numbering starts at `00_` for chapters and exercises.
 - Chapters are ordered in folders in `/content`.
 - Exercises are ordered in the folder with the corresponding topic in `.md` or `.ipynb` files.
 - Titles of chapters must be titles in the first file within the folder, e.g. `# Interpolation und Approximation` in `05_interp_approx/00_interpolation_Und_approximation.md`. Same goes for titles of sections and subsections, e.g. `Skripte und Funktionen` in `00_einleitung/02_first_steps/02_skripte_und_funktionen.ipynb`.

Also keep in mind the conventions from [JupyterBooks](https://jupyterbook.org/customize/toc.html#automatically-generate-your-toc-yml-file):
 - Each sub-folder must have at least one content file inside it
 - The ordering of files in _toc.yml will depend on the alphanumeric order of the filenames (e.g., folder_01 comes before folder_02, and apage comes before b_page)
 - If there is a file called index.md in any folder, it will be listed first.