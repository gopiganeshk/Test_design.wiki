1) POST - /e-auction/api/v1/seller/add-product - Adds a new product

		REQUEST : 

			public class SellProductRequest
			{
				public SellProduct Product {get;set;}
			}

			public class SellProduct{          
			 public string ProductName {get; set;}
			 public string ShortDescription {get; set;}
			 public string DetailedDescription {get; set;}
			 public Category Category {get; set;}
			 public decimal StartingPrice {get; set;}
			 public dattime Bidenddate {get; set;}
			 public SellerInformation SellerInformation {get;set;}
			}

			public enum Category{
			Painting,
			Sculptor,
			Ornament
			}
			public class SellerInformation{
			public string FirstName {get; set;}
			public string LastName {get; set;}
			public string AddressLine {get; set;}
			public string City {get; set;}
			public string State {get; set;}
			public int Pin {get; set;}
			public int PhoneNumber {get; set;}
			public string Email {get; set;}
			}

		RESPONSE

			public class SellProductsResponse
			{
			public bool productadded {get;set;}
			public int productId {get;set;}
			public string Message {get;set;}
			}
2) GET - / e-auction/api/v1/seller/show-bids/{productId} - Fetches details of all bids on product with product details

		Response :
			public class ShowBidResponse{       
			 public string ProductName {get; set;}
			 public string ShortDescription {get; set;}
			 public string DetailedDescription {get; set;}
			 public Category Category {get; set;}
			 public decimal StartingPrice {get; set;}
			 public dattime Bidenddate {get; set;}
			 public List<BuyerInformation> Bids {get;set;}
			}

3) DELETE - / e-auction/api/v1/seller/delete/{productId} - Deletes the product


		RESPONSE
			public class DeleteProductResponse
			{
			public bool productdeleted {get;set;}
			public string Message {get;set;}
			}

4) POST - /e-auction/api/v1/buyer/place-bid - Places a bid for a product

		REQUEST : 
			public class BidProductRequest
			{
				public BuyerInformation BidProduct {get;set;}
			}

			public class BuyerInformation{
			public int ProductId {get;set;}
			public decimal BidAmount {get;set;}
			public string FirstName {get; set;}
			public string LastName {get; set;}
			public string AddressLine {get; set;}
			public string City {get; set;}
			public string State {get; set;}
			public int Pin {get; set;}
			public int PhoneNumber {get; set;}
			public string Email {get; set;}
			}

		RESPONSE

			public class BidProductResponse
			{
			public bool BidSuccess {get;set;}
			public int BidId {get;set;}
			public string Message {get;set;}
			}

5) PATCH - /e-auction/api/v1/buyer/update-bid/{productId}/{buyerEmailld}/{newBidAmount} - Updates the bid amount
			OR
		  /e-auction/api/v1/buyer/update-bid/{bidId}/{newBidAmount} - Updates the bid amount - My Sugestion

		RESPONSE

			public class UpdateBidResponse
			{
			public bool BidUpdated {get;set;}
			public string Message {get;set;}
			}