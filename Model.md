# Model

##### Task (abstract)
Passenger_ID (int)<br>
Navigation (Navigation)<br>
Task_status ( String)<br>
Price (float)<br>
Picture (Bitmap) <br>
description (String) <br>

##### Requested Task

##### //Bidded Task
Bidded_list (ArrayList)

##### Assigned Task
Driver_id (int)<br>


##### Completed Task
Driver_id (int)<br>


##### Navigation
Driver_location (Geopoint)<br>
Start_Location (Geopoint)<br>
Target_location (Geopoint)<br>
Received_order_time (time)<br>
Time_estimation (time)<br>
Pick_up_time (time)<br>
Arrive_time (time)<br>
Distance (float)<br>
Estimated_price (float)<br>


##### User
(encryption) <br>
User_Id (String) <br>
Password (String) <br>
Name (string) <br>
Primary_address (String) <br>
Telephone (int) <br>
Email (String) <br>
Portrait (Bitmap) <br>
User_type (String) <br>
Rating (Float)<br>
(<br>
truck (Truck) <br>\
//Payment_inf (Payment)<br>
)<br>

##### Truck
Plate_number (String)<br>
Truck_color (String)<br>
Truck_type (String)<br>
Truck_brand (String)<br>

##### //Payment
(encryption) <br>
Card_holder_name(String)<br>
Card_num (int)<br>
Expire_date (date)<br>
CVV_num (int)<br>
Billing_address (String)<br>