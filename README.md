using System;

class HelloWorld 
{
    static void Main(string[] args) 
    {
        Console.WriteLine("Hello, World!");    
    }
}
using System;
using System.Web.UI;

public partial class Default : Page 
{
    protected void Page_Load(object sender, EventArgs e) 
    {
        Response.Write("Hello, World!");
    }
}
using System;
using System.Net.Http;
using System.Threading.Tasks;

class Program 
{
    static async Task Main(string[] args) 
    {
        using (var client = new HttpClient()) 
        {
            var response = await client.GetAsync("http://localhost");
            Console.WriteLine(await response.Content.ReadAsStringAsync());
        }
    }
}

