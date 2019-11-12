# Previous Fields

In case a field has been changed since the last modified date, a subelement called previous is added to the field.

While the field itself contains the current value of the field, the previous element shows which content the field had before the change.

Three data constellations are possible leading to three different types of Compound Employee API responses:

- Before the last modified date, no information existed about the employee’s marital status. In the
  meantime, the marital status was changed to Single (S).

  **Sample Code**

  ```xml
  <marital_status>
  	S
  	<previous><previous/>
  </marital_status>
  ```

  The context of this would be an INSERT.

- Before the last modified date, the employee’s marital status was Single (S). In the meantime, the marital status was changed to Married (M).

  **Sample Code**

  ```xml
  <marital_status>
  	M
  	<previous>S</previous>
  </marital_status>
  ```

  The context of this would be a CHANGE.

- Before the last modified date, the employee’s marital status was Married (M). In the meantime, the marital status information was deleted.

  **Sample Code**

  ```xml
  <marital_status>
  	<previous>M<previous>
  </marital_status>
  ```

  The context of this would be a DELETE.



[<<Previous](Delta-Transmission-Query-Response)