## Menu orders
Can be referred as "foodConf" or similar in code.
Their function is almost identical to resource configurations, with the exception of how they are saved in reservations.

They allow the reserver to make a menu order if there are atleast 5 work days between today and the reservation's date.
Sends an email to a specified email address which shows billing information. The emails are hard coded in \Pages\mod\functions.php.

The functions that send email are
mailToCatering($status,$foodInfo,$count,$FoodSplitFirst,$FoodSplitSecond,$id,$dayCounter,$restime,$seriesid)

mailToCateringDeleted($seriesid,$id)

To change the target emails change the value of $to variable in these functions.

	$to      = "";

To change the sender email that appears to the receiver, change the $headers variable's contents.

## Files

