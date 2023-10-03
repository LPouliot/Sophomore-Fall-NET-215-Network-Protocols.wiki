# Lab 6-1: Subnetting Enterprise Activity

## Starting Point
>
> Subnet Design for a Medical Center
>
> A Medical Center organization is using the 10.18.0.0/16 network for their internal subnets
>
> Answer the questions based on the following design:
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/7dff6543-6af5-439f-90d5-88fc9d7a424c)

## Question 1:
>
Fill in the Table with the closest subnet mask that will provide enough host IP's for the network:
>
<html>
<body>
<!--StartFragment-->

Subnet | CIDR | MASK
-- | -- | --
Main Hospital | /22 | 255.255.252.0
Patient Wireless | /22   |  255.255.252.0
Community Health Center | /23  |  255.255.254.0
Outpatient Clinic | /24  |  255.255.255.0
Rural Clinic North | /26  |  255.255.255.192
Rural Clinic South | /26  |  255.255.255.192

<!--EndFragment-->
</body>
</html>

## Question 2:
>
> Assign a network address to the subnet using the next available network ID:
>
<html>
<body>
<!--StartFragment-->

Subnet | CIDR | Network Address
-- | -- | --
Main Hospital | /22 | 10.18.0.0 
Patient Wireless | /22  | 10.18.4.0
Community Health Center | /23  |  10.18.8.0
Outpatient Clinic | /24  |  10.18.10.0
Rural Clinic North | /26  | 10.18.11.0
Rural Clinic South | /26  | 10.18.11.0

<!--EndFragment-->
</body>
</html>

## Question 3:
>
> Complete the table for valid subnet host ranges:
>
<html>
<body>
<!--StartFragment-->

Subnet | First Useable IP | Last Useable IP
-- | -- | --
Main Hospital | 10.18.0.1 |  
Patient Wireless |   |  
Community Health Center |   |  
Outpatient Clinic |   |  
Rural Clinic North |   | 10.18.11.62
Rural Clinic South |   |  

<!--EndFragment-->
</body>
</html>