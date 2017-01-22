
Create Windows login for GMSA account
```
CREATE LOGIN [artisticcheese\container_host$] FROM WINDOWS
sp_addsrvRolemember "artisticcheese\container_host$", "sysadmin"
```

```
Server Error in '/' Application.

VIEW SERVER STATE permission was denied on object 'server', database 'master'.
The user does not have permission to perform this action.

Description: An unhandled exception occurred during the execution of the current web request. Please review the stack trace for more information about the error and where it originated in the code. 

Exception Details: System.Data.SqlClient.SqlException: VIEW SERVER STATE permission was denied on object 'server', database 'master'.
The user does not have permission to perform this action.
```
After fixing permissions


```ASPX
<%@ Page Language="C#" %>
<%@ Import Namespace="System.Data" %>
<%@ Import Namespace="System.Data.SqlClient" %>
<script runat="server">
  protected void Page_Load(object sender, EventArgs e)
  {
      using (SqlConnection cn = new SqlConnection("server=192.168.1.188;database=master;Trusted_Connection=True;Application Name=containerTest"))
      {
          SqlCommand cmd = new SqlCommand();
          cmd.CommandText = "select c.net_transport,c.protocol_type,c.auth_scheme,s.program_name from sys.dm_exec_connections c join sys.dm_exec_sessions s on c.session_id = s.session_id";
          cmd.Connection=cn;
          cn.Open();
          SqlDataReader rdr = cmd.ExecuteReader(CommandBehavior.CloseConnection);
          Response.Write("<TABLE>");
           while (rdr.Read())
            {
                
                Response.Write(String.Format("<TR><TD>{0}</TD><TD>{1}</TD><TD>{2}</TD><TD>{3}</TD></TR>", rdr.GetString(0), rdr.GetString(1), rdr.GetString(2), rdr.GetString(3)));
            }   
      }
  }
</script>
```
Page output 
```
Shared memory	TSQL	NTLM	SQLServerCEIP
Shared memory	TSQL	NTLM	Microsoft SQL Server Management Studio
TCP	TSQL	NTLM	containerTest
Shared memory	TSQL	NTLM	Microsoft SQL Server Management Studio - Query
Shared memory	TSQL	NTLM	Microsoft SQL Server Management Studio - Query
```