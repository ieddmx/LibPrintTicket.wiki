LibPrint project

To start using this library you must import as dll and then call it.
In C# 
using LibPrintTicket;

In function:
Ticket ticket = new Ticket();

ticket.FontSize = VarSize; // You can set the font size.

ticket.AddHeaderLine("■■■ RECEIPT ■■■"); // You start to write de document, you can add multiple headers as you want.

ticket.AddSubHeaderLine("Client:" + ClientsNameVariable);//you can set sub headers for print info less highlighted.

ticket.AddItem(Quantity, ProductName, Price);// You print An Item

ticket.AddTotal("TOTAL", Total);// You set the total

ticket.AddFooterLine("PLEASE SAVE YOUR TICKET");// You can set header messages as you need

ticket.AddFooterLine("------------------------------");

If you need an image in ticket:

MemoryStream ms = new MemoryStream(YourImageAsByte[]);

ticket.HeaderImage = System.Drawing.Image.FromStream(ms);

--------------------------------------------------------------
FOR PRINT:
ticket.PrintTicket(PrinterName);// You need set the exact name of your printer.