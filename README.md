<img width="1919" height="1076" alt="image" src="https://github.com/user-attachments/assets/e1750517-ab81-45a5-ab32-4cb5daa67dc7" /><img width="1259" height="698" alt="image" src="https://github.com/user-attachments/assets/574570e1-af80-4835-a2af-f6dc9b044c67" /># tableauTutorial

1. Open Tableau and click on the "Text file" nav bar on the left panel
<img width="1919" height="1078" alt="image" src="https://github.com/user-attachments/assets/9133c3c9-7291-486b-8b03-ffcec39cb469" />

2. Once clicked, an Open window will pop up, choose your desire file, I'm using vgsale.csv file which is a dataset about Video Game Sales
   (can be downloaded from:https://www.kaggle.com/datasets/gregorut/videogamesales )
<img width="1425" height="916" alt="image" src="https://github.com/user-attachments/assets/a8b10048-0948-4340-a934-1950dbe56e67" />

3. A new window will opens up, creating a new Book based on the opened dataset
   * On the right bottom panel, we can observe the overview of the uploaded dataset
   * Here, you can bring other table(s) and can join them together and create relationship
<img width="1919" height="1077" alt="image" src="https://github.com/user-attachments/assets/01d46705-7241-42bf-8b5f-60384135d015" />
   * Tableau will categorize the type of data in each of the field as shown in the middle panel (String, Numeric...)
<img width="1919" height="1072" alt="image" src="https://github.com/user-attachments/assets/db82dd01-a956-4f94-9b18-51d0f7146001" />

4. Click on the Sheet 1 on bottom left to go to your worksheet and that's where you can build your visualizations, charts and graphs
<img width="826" height="416" alt="image" src="https://github.com/user-attachments/assets/0ffd8e82-41ea-46e2-87a1-8d57085f4645" />

5. As you can see, in the worksheet on the left panel, all the fields in the dataset are listed
<img width="1919" height="1059" alt="image" src="https://github.com/user-attachments/assets/23ba1b29-10d6-4ee5-b94b-317d482201c4" />

6. Tableau also created some calculated fields based on the provided dataset as shown below
<img width="619" height="1077" alt="image" src="https://github.com/user-attachments/assets/1e3c9f62-9608-4926-9739-34a1aca9dc58" />
<img width="526" height="1075" alt="image" src="https://github.com/user-attachments/assets/f919971a-ffb8-40b0-8518-81d47b80060b" />

7. On the right side, a lists of visualizations are listed and will only become available once we starts dragging and dropping our fields from the left panel into the sheet
<img width="405" height="1076" alt="image" src="https://github.com/user-attachments/assets/23b0ab9e-d8f3-4dff-b056-8413e14d0fc6" />

   * If you hover over those visualizations, you can see what are you required to use in order to create the visualization
   * I'm hovering over the pie chart and we can see the required fields are "Measure" & "Dimension"
<img width="388" height="1057" alt="image" src="https://github.com/user-attachments/assets/44d6e7ba-f527-4a2e-bf0b-895f0fb26015" />

  * On the left side, in the Data tab, the Dimension are the fields above the border line:
  <img width="338" height="301" alt="image" src="https://github.com/user-attachments/assets/d8cf385d-040c-4aa8-bab1-1b84f1772f25" />
  * On the other hand, Measure are the fields below the border (in lots of time, numerical are going to be Measure):
  <img width="342" height="274" alt="image" src="https://github.com/user-attachments/assets/7aac27b8-6495-4abe-a75c-f8f14192402d" />

8. Let's start dragging the field into the sheet first 
   * then I'm dragging the field Global Sales into the left side of the sheet:
<img width="1071" height="1078" alt="image" src="https://github.com/user-attachments/assets/8ebd75c7-29bd-4ba1-9b25-2309e9e3c345" />
   * The field then will become the Row of that visualization
<img width="1495" height="1077" alt="image" src="https://github.com/user-attachments/assets/970a3df2-8f6a-47ca-9469-2d818de99338" />
   * Tableau will automatically calculated the numeric field and create the sum of that field:
<img width="492" height="316" alt="image" src="https://github.com/user-attachments/assets/3d35b2bb-b396-4f9f-91ea-aa800045aa1f" />
   * You can also drag the field onto the Rows or Columns at the top of the sheet:
<img width="1259" height="698" alt="image" src="https://github.com/user-attachments/assets/fdf3db38-09fb-4dad-933b-40aace79c7dc" />
   * You can also drag it into the middle of the sheet and Tableau will choose the suitable visualization for your chosen field:
<img width="1130" height="1079" alt="image" src="https://github.com/user-attachments/assets/b2a80a87-e5be-43b0-a5ec-5ffb4aa34e47" />

9. Let's drag the Year field as the column:
<img width="1039" height="1024" alt="image" src="https://github.com/user-attachments/assets/601f846b-84c4-4a0b-a908-dfa1d2e339a9" />

10. As soon as you drop the Year field into the column, the visualization will automatically be created
<img width="1269" height="965" alt="image" src="https://github.com/user-attachments/assets/eaebdb06-493a-4520-b72b-838a09cbc185" />

11. Drag the field Genre onto the Mark panel in Middle left panel
<img width="945" height="1079" alt="image" src="https://github.com/user-attachments/assets/2680b38c-30e6-4aef-a369-bd214cae5100" />

12. As we can see, the Global sales line are now categorize into their very own Genre:
<img width="1918" height="1074" alt="image" src="https://github.com/user-attachments/assets/87545724-f9cb-4f89-8d14-6a94ad3d417e" />
   * hover over the line and we can see which genre the line belongs to:
<img width="1062" height="719" alt="image" src="https://github.com/user-attachments/assets/b2b2b16c-c5b7-40d2-9c06-101528a3bffb" />

13. Let's differentiate the Genre by assigning colour to those Genre by clicking on the left tree map icon on the left of the Genre in the Mark panel:
<img width="301" height="547" alt="image" src="https://github.com/user-attachments/assets/c15b901c-16b1-4861-9ef7-b0ba671fce41" />
   * Click on the colour option and the lines will starts to differentiate between one another with Legend on the right panel of the screen:
<img width="1426" height="918" alt="image" src="https://github.com/user-attachments/assets/f226013c-6934-4fbb-83a6-e918110656b5" />

14. Drag Platform into the Filter panel:
<img width="759" height="1079" alt="image" src="https://github.com/user-attachments/assets/5aba8f87-ad36-4e39-910b-a8fb6865a414" />
   * a window will opens up to allow you to select which platform you want to choose, I'll go with All and click ok:
<img width="657" height="876" alt="image" src="https://github.com/user-attachments/assets/cc421a30-c21e-45d9-82b3-0da5318a4e12" />
   * On the right panel, we can see the platform are all selected and taken into account for the visualization:
<img width="502" height="1078" alt="image" src="https://github.com/user-attachments/assets/622c9f68-89be-4847-aaa1-341b77001fcd" />
   * I diselect all the platform and only choose the PS, PS2, PS3 and PS4, the visualization then will change according to the filters:
<img width="1383" height="907" alt="image" src="https://github.com/user-attachments/assets/612aa508-88fb-4b34-bb1b-e7463bb3ebf0" />

15. Using the steps above, I created new visualization of Histogram in a new sheet:
<img width="1457" height="965" alt="image" src="https://github.com/user-attachments/assets/91a770dc-d4e0-40bb-985c-eaebd2296606" />

16. Go down on the sheet number, and click on the New Dashboard:
<img width="424" height="101" alt="image" src="https://github.com/user-attachments/assets/87a3fa2b-862b-4928-8c9b-6a6c5f4337ad" />

17. Then we'll be directed into the Dashboard sheet as shown below:
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2915893f-eb72-43b2-9f62-06c3caf53ad1" />

18. Drag Sheet 1 and Sheet 2 from the Sheets panel into the middle of the Dashboard sheet and we can see:
<img width="1919" height="1076" alt="image" src="https://github.com/user-attachments/assets/21db1a82-fec7-49b0-b02c-d55f82818fa5" />

19. Drag Text from Objects panel into the screen:
<img width="339" height="396" alt="image" src="https://github.com/user-attachments/assets/36725831-8adc-4b5e-8345-7cfc0067141b" />
   * Edit the text:
<img width="658" height="359" alt="image" src="https://github.com/user-attachments/assets/176bf491-1378-4267-a7a3-90f16143f297" />

20. Final result: Simple Video Games Global Sales Dashboard:
<img width="1918" height="1076" alt="image" src="https://github.com/user-attachments/assets/3ecdfc6a-5102-4927-99a5-0a48500a3f1d" />

