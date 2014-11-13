from tttt import XmlManager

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

