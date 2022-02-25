Generics or in other words any kind of JSON data can be converted into struct array data using single API function.
To begin with first we have to use create the extension function of the URL SESSIONS like this:



extension URLSession{
    
    enum CustomError: Error{
        case InvalidURL
        case incalidDate
    }
    func request<T: Codable>(url: URL?, expecting: T.Type, completion: @escaping (Result<T,Error>) -> Void){
        guard let url = url else {
            completion(.failure(CustomError.InvalidURL))
            return
        }
        
        let task = dataTask(with: url){
            data , _, error in
            guard let data = data else{
                if let error = error{
                    completion(.failure(error))
                }else{
                    completion(.failure(CustomError.incalidDate))
                }
            return
        }
            do {
                let result = try JSONDecoder().decode(expecting, from: data)
                completion(.success(result))
            }
            catch{
                completion(.failure(error))
            }
    }
        task.resume()
    }
}


You can create an extension file for this so that you don't have to worry about putting it in the same source code file. 
The new file can be located anywhere with whatever name you want and it will still work.


The second step should be model creation : 
For this API the model looks like this 
struct Users : Codable{
    var id: Int
    var name: String
    var username: String
    var email: String
    var address: Address
    var phone: String
    var website: String
    var company : Company

}
struct Address : Codable{
    var street: String
    var suite: String
    var city: String
    var zipcode: String
    var geo : Geo
}
struct Geo : Codable{
    var lat: String
    var lng: String
}
struct Company : Codable{
    var name: String
    var catchPhrase: String
    var bs: String
}
//{
//  "id": 1,
//  "name": "Leanne Graham",
//  "username": "Bret",
//  "email": "Sincere@april.biz",
//  "address": {
//    "street": "Kulas Light",
//    "suite": "Apt. 556",
//    "city": "Gwenborough",
//    "zipcode": "92998-3874",
//    "geo": {
//      "lat": "-37.3159",
//      "lng": "81.1496"
//    }
//  },
//  "phone": "1-770-736-8031 x56442",
//  "website": "hildegard.org",
//  "company": {
//    "name": "Romaguera-Crona",
//    "catchPhrase": "Multi-layered client-server neural-net",
//    "bs": "harness real-time e-markets"
//  }
//},


notice that the only issue I was facing earlier was not being able to create a correct model. So make sure model name matches the API call name as well.
And the instance would look something like this :    private var user: [Users] = []




That being said the final thing you have to worry about is calling the function in the view did load.
So create a fetch function in the page and should look like this


    func fetch(){
        URLSession.shared.request(url: userURL, expecting: [Users].self) { [weak self] result in
            
            switch result{
            case .success(let users):
                DispatchQueue.main.async {
                    self?.user = users
                    print(self?.user)
                }
            case .failure(let error):
                print(error)
        }
    }
}

as seen above the expecting shows what kind of data is passed to our request function and to only accept that kind of data.
You can use the same function for several API calls for different kind of datas.