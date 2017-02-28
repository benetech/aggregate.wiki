Form Administration: Non-technical method to create and host forms of a repeatable format. Forms need to include text-based questions in multiple languages, GPS input, camera input, calculated answers based on other questions, and photo-based visual questions. There must be an ability to isolate forms such that each region gets specific forms.

 
Form isolation can be achieved by assign specific form to a region in our version of ODK Aggregate

Form has to include:

- ability to complete text-based demographic information. Demographic information can include: age – integer type, gender – selectone type, race - text type, income - integer, marital status – selectone type, employment status - selectone type, nationality - selectone type

- multi-language forms – to achieve this you need to add column display.text.<language> in survey worksheet and <language> row for setting_name column in settings worksheet.

- picture-based multiple choice questions – it’s easy to achieve by adding column display.image to choices worksheet.

- questions to be automatically filled-in based on previous answers (intra-survey calculation) – it can be done by adding javascript expression in calculation column. You can also use calculations in condidtion column (for skip logic). Additionally you can add calculates worksheet and call some defined there function by name.

- GPS and camera input – you need to use accordingly geopoint and image/video type.