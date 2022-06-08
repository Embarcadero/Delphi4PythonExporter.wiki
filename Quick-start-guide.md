# Introduction

Delphi4Python Exporter is an offering to the people who doesn't have Delphi expertise but want to take advantage of Delphi IDE's GUI design capabilities. You can export the UI of both:
* VCL applications
* FMX applications

Most importantly you can take advantage of assigning empty event methods at design time. This reduces the tedious work of coding the events and their associated methods in the Python code.

# Detailed guide to export UI of a GUI application

For a quick usage, please refer to the README: https://github.com/Embarcadero/Delphi4PythonExporter#usage

* First step is to design the UI of the GUI application by placing all the components on the Form window.
* On the menu bar, select **Tools > Export to Python**. We have two options here:
  * Export entire Project
  * Export selected Forms under the project

## Export entire Project

When we export entire project, the Application Initialization will happen in a separate python file. Whereas, the logical implementation of the application will happen in other python files. For example, let's consider a minimal Multi-Device (FMX) application consisting of two forms. We've added a [*Simple Demo*](https://github.com/Embarcadero/Delphi4PythonExporter/tree/main/Samples/Simple_Demo) to the Samples folder in the repo. Say,

* <u>Project name</u>: D4P_export_demo
* <u>Form1.pas</u>: parent_window.pas
* <u>Form2.pas</u>: child_window.pas

Please download all the files in the [*Simple Demo*](https://github.com/Embarcadero/Delphi4PythonExporter/tree/main/Samples/Simple_Demo) folder and open the [`D4P_export_demo.dproj`](https://github.com/Embarcadero/Delphi4PythonExporter/blob/main/Samples/Simple_Demo/D4P_export_demo.dproj) project file in the RAD Studio IDE.

![image](https://user-images.githubusercontent.com/17174106/170858364-6b7aba16-2cbc-486a-8c15-c5c52ad8b3ca.png)

The Form images of the `parent_window`(Parent_Form) and `child_window`(Child_Form) are:

![image](https://user-images.githubusercontent.com/17174106/170858431-133db2c6-7085-456f-8fe7-640b6401e66d.png)
![image](https://user-images.githubusercontent.com/17174106/170858462-bedc6b2f-8fa9-47a3-91be-6952c4aeea3b.png)

* Let's create an event method for `OnClick` event of the **`Press Me`** button on the `Parent_Form`.

![image](https://user-images.githubusercontent.com/17174106/170858986-f6a051e7-b0be-4ed0-b144-ea961490cf7b.png)
![image](https://user-images.githubusercontent.com/17174106/170859005-d220651a-b3a1-41d1-b754-a62f73d084f4.png)

* Then on double click on that `my_buttonClick` event, the code for it's event method gets created. Now, please type at least a single comment in it;

![image](https://user-images.githubusercontent.com/17174106/170859155-e2f24717-5ced-48fe-8fe0-e765e4beb12c.png)
 
* The entered comment in the event method will make sure the method doesn't go away as we save the file. No need to write any run-time implementation code because we don't export the run-time implementation using the Delphi4PythonExporter yet. We have ideas to provide support to export the run-time code implementation from Delphi to Python codebase in future. The major idea here is to create event methods at design time to export them to python to reduce time and effort to create them manually in python.

* Then we shall export the entire application project using **Tools>Export to Python>Export Entire Current Project**

![image](https://user-images.githubusercontent.com/17174106/170860058-559c216b-1986-4058-bcf6-cd23b18a2449.png)

* Observe that the Application Main Form is set to `parent_window.Parent_Form` out of two available forms because we created it first. We have provided links to download and install DelphiVCL and/or DelphiFMX to use this exported application with those python packages.

As a result, Exporter creates 3 Python files and 2 form files:
* [`D4P_export_demo.py`](https://github.com/Embarcadero/Delphi4PythonExporter/blob/main/Samples/Simple_Demo/Python_Export/Export_whole_project/D4P_export_demo.py) file that contains the Application Initialization
* [`parent_window.py`](https://github.com/Embarcadero/Delphi4PythonExporter/blob/main/Samples/Simple_Demo/Python_Export/Export_whole_project/parent_window.py) file and it's form file [`parent_window.pyfmx`](https://github.com/Embarcadero/Delphi4PythonExporter/blob/main/Samples/Simple_Demo/Python_Export/Export_whole_project/parent_window.pyfmx)
* [`child_window.py`](https://github.com/Embarcadero/Delphi4PythonExporter/blob/main/Samples/Simple_Demo/Python_Export/Export_whole_project/child_window.py) file and it's form file [`child_window.pyfmx`](https://github.com/Embarcadero/Delphi4PythonExporter/blob/main/Samples/Simple_Demo/Python_Export/Export_whole_project/child_window.pyfmx)

The form file extension for VCL applications is `.pydfm`. Now it's your turn to create assign a functionality to event method `my_buttonClick` in `parent_window.py` file. First it'll be an empty event method with `pass` in it as part of the export. Let's add some code to `parent_window.py` file manually to achieve a desired functionality of our choice.

![image](https://user-images.githubusercontent.com/17174106/170861758-b57fde9d-948e-497f-bc78-09ec73797289.png)

* The streamer will load the events and properties from the form files automatically as we run the python code.

Here, as an example we're assigning the text in the Edit box of `parent_window` to the empty string of a label in `child_window` as we click on the `Press Me` button.

![image](https://user-images.githubusercontent.com/17174106/170861939-85135cbb-ba6b-45a4-ae4e-c3d90002de1e.png)

Find more explanation about how to create GUI application using DelphiFMX and DelphiVCL, please check out our ebook: https://embt.co/PythonGUIBundle.

## Export selected Forms

* We can export all the selected forms using this option. 
* This option will not create a separate Application initialization python file. 
* If you're creating individual different applications in separate delphi(`.pas`) files, then you can have initialization ticked for all of them
* Here, we're creating a single multi window application. So, we can just tick the `Initialize` option only for the MainForm (`Parent_Form`).

![image](https://user-images.githubusercontent.com/17174106/170862484-2074bbc8-c743-41a7-b11d-119930d70458.png)

* Please observe that we provided the results of the export in [*Export_forms_seperately*](https://github.com/Embarcadero/Delphi4PythonExporter/tree/main/Samples/Simple_Demo/Python_Export/Export_forms_separately) folder.
* Now you can observe that there's no separate Application initialization file and initialization happens as part of the [`parent_window.py`](https://github.com/Embarcadero/Delphi4PythonExporter/blob/main/Samples/Simple_Demo/Python_Export/Export_forms_separately/parent_window.py) file.

![image](https://user-images.githubusercontent.com/17174106/170862631-7f276013-6040-4bb4-9af4-e671317f53ad.png)

* You can now add the code for further imports, event method logics manually in Python files like we've shown in the previous case.


