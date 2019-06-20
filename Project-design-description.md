Project is separated in 5 sub projects.
1. DataAccessModels - Contains model for each table in DataBase. BaseEntity contains default fields ( Id, CreatedAt, ModifiedAt, IsDeleted), and other entities extend it.

2. EFDataAccess - Contains DbContext, configuration of each Model, default entity values. In entity configurations, relations and allowed values for fields are set. On migration all configurations are applied to DataBase.

3. Application - This project contain core base functionalities which explains how each of function should work independent from DBMS. It contains:
  - DTOs(Data Transfer Objects) 
     -RequestDTOs : Defines format for data input.
     -ResponseDTOs: Defines format for data output.
  - Interfaces: Contains base generic interfaces for CRUD operations.
  - Commands: Contain interfaces for each command in our project. Implements base interface for each CRUD operation 
       over that entity. Defines what is input, what is output of each command.
  - Exceptions : Custom exceptions. NotFound, Exists ect
  - Searches : Defines search parameters for search over specific entities. Search parameters are sent threw Query string.
  - PaginateResponse: Contains generic format for paginated response. It contains current pages, total pages and Data
    which page has. Parameters for pagination are sent to controller threw Query string and are defined in Search for that
    specific entity. At moment pagination is implemented only for Rent entity.
  - LoggedUser: Used for API authorization.

4. EFCommands - Core functionalities, business logic of our project. Contain class for each function that our project
   does. All commands are separated following Single Responsibility Principle. Commands for each entity are separated in
   folders. Commands implement interfaces defined in Application project.

5. API - Contain controller for each entity. Each route returns specific status code and data if it returns any. By
   following design of our project, we removed all logic from controllers. By dependency injection, commands are
   implemented for each functionality.

   Dependency injection for commands:
   How it works: Commands are not instanced directly in controller. We just tell controller which interfaces will be used.
   In startup of our API we define which command will be instanced when controller is called. Our dependency container
   contains instances of all commands. So just by changing instance of command for specific interface, we change whole
   logic of how it works. But changes are not needed in our controller. Any class that implements our interface can be
   instanced in Dependency container.

   services.AddTransient<IGetRentsCommand, EFGetRentsCommand>();
   
   So for interface IGetRentsCommand for getting Rents in Rent controller we instance EFGetRentsCommand and it's logic.
   How interface looks: 
   public interface IGetRentsCommand : ICommand<RentSearch, PagedResponseDTO<RentResponseDTO>>

	{

	}

   Base interface:

   public interface ICommand<TRequest, TResult>

	{

		TResult Execute(TRequest request);

	}

   Command that implements our interface and that get instanced by dependency injection:

   public class EFGetRentsCommand : BaseEFCommand, IGetRentsCommand
   {

     //… some code

     public PagedResponseDTO<RentResponseDTO> Execute(RentSearch request)

		{
                   //… logic
                }
   }
   
   Email sending in our API with singleton.
   Port and credentials for email are defined in project environment and when singleton ( class made in project
   folder Email ) is instanced those parameters are used. 


   Usage of email in our commands.

   public class EFInsertRentCommand : BaseEFCommand, IInsertRentCommand
	{
		readonly IEmailSender _emailSender;

		public EFInsertRentCommand(AIContext context, IEmailSender emailSender) : base(context)

		{
			_emailSender = emailSender;
		}
                //… some code

                _emailSender.Body = "...";

                _emailSender.Subject = "...";

	        _emailSender.ToEmail = rent.Email;

		_emailSender.Send();

                //… some code

   In our project email is sent when new Rent is made, to inform customer that his reservation is made. When vehicle is
   picked up and when it's returned, customer is informed about it via email also.
   
   //… more information will added soon, and information will be updated.
   
   ![a](C:\Users\Shomy\Desktop\asp.svg)
   
   

   



                  