**Taking a few days to get documentation and code sorted, feel free to email me for questions**

<img src="http://www.freeimageslive.com/galleries/workplace/office2/preview/coloring_pencils.jpg" alt="pencil icon" width="30%", height="30%" />

**Tk_text_xml is a Python3 tkinter text plugin to easily save and load multiple font styles.**

Welcome to the Tk_text_xml wiki. Please choose your topic from the sidebar on the right.


The plugin is not yet released as a pip or anything like that. (needs to be a little bit more stable)

View a demo video here...

as easy as..

tag_manager = XmlManager(text)

Then bind these to your callback buttons or hotkeys

tag_manager.change_style('bold')
tag_manager.change_style('italic')
tag_manager.change_style('solid') #underline
tag_manager.change_style(('family',value))
tag_manager.change_style(('size',value))

on save
xml_data = tag_manager.save_with_xml()
	
on load
data = tag_manager.load_xml(xml_data)	






