Description of an algorithm:

Overall the generated binary file consists of 2 parts: lines (or records) and the meta section contaning information about the compressed text.

The algorithm uses 3 basic ideas:
	
	1. Symbols are assigned an integer value, beginning from 1, and then put to a dictionary (mapping code to symbol name's bytes). The dictionary is later saved in the meta section.

	2. As there are a lot of repeated values there is no need to record them all. Especially if they go sequentially as is frequently the case (times for example, or sizes). Therefore I add a special byte (called mask) indicating presence of a field for each line. We have 8 fields fortunately, therefore we have a dedicated bit for each field. Whether the field is included or not is decided on whether it repeats the previous value (yes, too simplistic but I had to start with something).

	3. Also, integral fields (or BSIL - byte/short/int/long) can be put appropriately depending on their value - that is, if the field's value is within the short's range - it will be saved as a short. We have 5 such fields - price, symbolcode, sendtime, recvtime and size. Price is explained below. For other 4 fields I add another byte - 4 bit pairs. Each bit pair is assigned to a separate field and contains information about the type. Each bit pair can have 4 values - and we have 4 types in a BSIL; so 00 is for a byte, 01 - short, 10 - int and 11 - long.

	4. Price is encoded as BSIL + 1 byte. The BSIL is just the same double without its floating point. The first 4 bits of the byte contains information about the so called precision - namely the number of digits after the floating point. The last 4 digits encode the information about the BSIL's exact type as explained in the previous point.
	
	5. For exchanges and conditions I made the following assumption - there very few of them - 4 in fact. Therefore an exchange, a side and a condition can be packed into 1 byte. First two bytes are for an exchange, next 3 - for a side (as we have 5 sides) and the next 2 - for a condition. We still have 1 bit which can go to either exchange or condition, whichever would need it;

With the above in mind here is a structure of a record:

 	mask - byte indicating presence of each field in a record; mask's bits are set depending on whether a respective value is identical to the previous one; mandatory;
 	price precision (and type); its presence depends on mask's 8th bit;
 	price converted to a BSIL as explained above; presence depends on mask's 8th bit;
 	exchange, side and condition encoded to 1 byte as described above; presence depends on mask's 7th bit;
 	type information for the following 4 fields - 1 byte; mandatory;
 	symbol encoded to a BSIL - beginning from 1 upwards; presence depends on mask's 4th bit;
 	sendtime, recvtime, size are just BSIL values; their presence depends on mask's 3rd, 2nd and 1st bits respectively.