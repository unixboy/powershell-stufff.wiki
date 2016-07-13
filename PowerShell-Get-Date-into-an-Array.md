If((Get-Date).DayOfWeek -eq "Monday"){
    "It is Monday, executing script"
}Else{
    "Not Monday! Abort!"
}




"1/26/2015 1:00 AM"
"2015-01-26"
"Sunday"
((Get-Date -Format "M/dd/yyyy") + " " + "1:00 am").ToUpper()
(Get-Date -Format "yyyy-MM-dd")
(Get-Date).DayOfWeek
for ($i = 0; $i -lt 7; $i++)
 {
$d = ((Get-Date -Format "M/dd/yyyy").AddDays($i))
$d
 }


















First, you are over complicating things. To see if it is Monday simply do:

If((Get-Date).DayOfWeek -eq "Monday"){
    "It is Monday, executing script"
}Else{
    "Not Monday! Abort!"
}
So getting back to what you asked for... an array with the days of the week in it. This is where [Enum] comes in real handy. You already have used [DayOfWeek] to cast "Monday" as an actual day object not just a string, but you want all of the days from that type. To do that you can use [Enum]'s getvalues() method as such:

$Days = [Enum]::GetValues([DayOfWeek])
Now, I think I'll try and guess what you were getting at, trying to get the next Monday's date if the script is not run on a Monday. If you want the previous Monday just change the $i++ to $i-- in the following code:

If((Get-Date).DayOfWeek -ne "Monday"){
    $i=0
    While((get-date).AddDays($i).DayOfWeek -ne "Monday"){$i++}
    "The next valid day to run this script is $((get-date).AddDays($i).ToShortDateString())."
}Else{
    Do Stuff Here
}



Ended up doing:

for ($i = 1; $i -le 7; $i++)
{
 $d = ((Get-Date).AddDays($i))
 $d2 = $d.ToString("M/dd/yyyy")
 $d2
}
Output is:

1/28/2015
1/29/2015
1/30/2015
1/31/2015
2/01/2015
2/02/2015
2/03/2015