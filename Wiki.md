# SwiftUI Core Location Tutorial

## Overview
This project is focused on using CoreLocation, Google Places API, and FireBase.
Adding CoreLocation features to your IOS apps is a pretty seamless process. Let's run you through the process.

## Getting Started
- You will need Xcode 16 or higher.
- You will also need to create a FireBase account if you would like to store your data, you can make it here https://firebase.google.com.
- Lastly, we will be using Google Places API (new) and their nearby search feature https://developers.google.com/maps/documentation/places/ios-sdk/nearby-search.


## Steps

1. ### Adding permissions

Once you've created your empty project in Xcode you will need to go to Settings -> info. Press the + next to Bundle name, and insert Privacy - Location When In Use Usage Description. Once you've done that there will be a string value to the right that asks for the text that displays to the user when asking permission. This is basically telling the user why you need their permission, make sure this is convincing because if they say no you won't be able to get their location. 


<img width="927" alt="Screenshot 2025-04-18 at 8 20 29 PM" src="https://github.com/user-attachments/assets/2ed31fcf-da45-4377-bf66-6e0d89cc02a4" />

2. ### Creating an account in FireBase and Google Places API (new)

Firebase has a very in depth guide on how to get started with creating an account. https://firebase.google.com/docs/ios/setup

**We are using Firestore Database and Storage**

Google has good documentation for creating a Google Cloud project. https://developers.google.com/maps/documentation/places/ios-sdk/cloud-setup

**Once you have your account set up you will want to enable Places API (new)**

<img width="1440" alt="Screenshot 2025-04-18 at 8 43 06 PM" src="https://github.com/user-attachments/assets/81c84c95-259e-4bf7-bd57-681c0fac70a5" />

They will give you an API key which I will show you where to store later.

After creating your Firebase project, download the `GoogleService-Info.plist` file and add it to your project by dragging it into your Xcode project navigator.

### Setting up Firebase dependancies

Next, add the Firebase dependencies to your project using Swift Package Manager:
1. Go to File -> Add Packages...
2. Enter the Firebase iOS SDK URL: https://github.com/firebase/firebase-ios-sdk
3. Select the Firebase products you need: FirebaseFirestore and FirebaseStorage set the targets of those two for your app name.

### Setting up Google Places SDK dependencies

Add the Google Places SDK to your project using Swift Package Manager:
1. Go to File -> Add Packages...
2. Enter the Google Places SDK URL: https://github.com/googlemaps/google-maps-ios-utils
3. Select the GooglePlaces package

# Adding the code

## Managers. 
Here is where you create your location manager.

Create a file called LocationManager.swift

What the location manager does is bridge your app and the device's GSP/location services.

A useful tutorial I found to help (which my code is based on) https://www.andyibanez.com/posts/using-corelocation-with-swiftui/

```swift
import CoreLocation


class LocationManager: NSObject, ObservableObject, CLLocationManagerDelegate {
    // creates instance of CLLocationManager
    private var locationManager = CLLocationManager()
    
    // optional location property - this lets UI know when its value changes
    // can be nil so needs to be handled accordingly
    @Published var location: CLLocation?
    
    // initializer
    override init() {
        // calls super's initializer (NSObject)
        super.init()
        
        // dont understand tbh lol
        self.locationManager.delegate = self
        
        // Sets desired accuracy for location updates
        self.locationManager.desiredAccuracy = kCLLocationAccuracyBest
        
        // requests permission to use location services
        self.locationManager.requestWhenInUseAuthorization()
        
        // starts updating the users location
        self.locationManager.startUpdatingLocation()
    }
    
    // this gets called when the location manager gets an updated location
    func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
        // unwraps last location
        guard let location = locations.last else { return }
        self.location = location
    }
    
    // called when authorization changes
    func locationManager(_ manager: CLLocationManager, didChangeAuthorization status: CLAuthorizationStatus) {
        switch status {
        case .notDetermined:
            self.locationManager.requestWhenInUseAuthorization()
        case .authorizedWhenInUse, .authorizedAlways:
            self.locationManager.startUpdatingLocation()
        case .restricted, .denied:
            // Handle restriction or denial
            break
        default:
            // catch all statement
            break
        }
    }
}
```


### In your app file, which will be called YOUR_PROJECT_NAMEApp.swift, 

Add this code, **Here is where you include your API key from google places**

What this does it initialize Google Places and Firebase.

```swift
import SwiftUI
import GooglePlaces
import Firebase
class AppDelegate: NSObject, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey : Any]? = nil) -> Bool {
        GMSPlacesClient.provideAPIKey("YOUR API KEY")
        FirebaseApp.configure()
        print("AppDelegate's didFinishLaunchingWithOptions is running")
        return true
    }

}
```

Make sure to add this below to actually call the initialization. **RoamApp is just my version, yours will be named differently**

```swift
@main
struct RoamApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate
    @StateObject private var locationManager = LocationManager()
    @StateObject private var locationViewModel = LocationViewModel()
    
    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(locationManager)
                .environmentObject(locationViewModel)
        }
    }
}

```

# ViewModels

Next you will need to create a file called LocationViewModel.swift

What this does is create a list of locations, we call @MainActor because this will update the screen and needs to be on the main thread.

This code below references two other pieces of code which I will show and explain below. The code I am referring to is LocationData and the function addLocationItem.

```swift
import Foundation

@MainActor
class LocationViewModel: ObservableObject {
    @Published var locations: [LocationData] = []

    func addLocationItem(location: LocationData) {
        Task {
            await addLocation(location: location)
        }
    }
}
```

## Data files

The first file you need to create is LocationData.swift
What this file does is take in the data from the location manager (the name comes from google places api) and put it into a codable struct that can be accessed in a list which is the first piece of code I referenced just above this.

This is stored in Firebase Firestore
```swift
import Foundation
import GooglePlaces

struct LocationData: Identifiable, Codable {
    var id = UUID()
    var name: String?
    var latitude: Double
    var longitude: Double
    var date = Date()
    var imageUrl: String?
}
```

The second file you need to create is ImageData.swift

What this is used for is the returned photo metadata from the google places api. This is what is stored in firebase Storage
```swift
import Foundation

struct ImageData: Identifiable, Codable {
    var id = UUID()
    var locationId: UUID
    var url: String
    var filename: String
} 
```


## Firebase Helper

This is the next thing that is referenced in the LocationViewModel code.

What this does is create the functions that you use in your view to handle the data that is passed in.

### Create a file called FireBaseHelper.swift

```swift
import FirebaseFirestore
import Foundation
import GooglePlaces
import FirebaseStorage
import SwiftUI

let db = Firestore.firestore()
let storage = Storage.storage()
var listener : ListenerRegistration? = nil

func addLocation(location: LocationData) async {
    do {
        try await db.collection("locations").document(location.id.uuidString).setData([
            "name": location.name ?? "error getting name",
            "latitude": location.latitude,
            "longitude": location.longitude,
            "date": location.date,
            "imageUrl": location.imageUrl as Any
        ])
        print("Location added successfully")
    } catch {
        print("Error adding location: \(error)")
    }
}

func uploadImage(image: UIImage, locationId: UUID) async -> String? {
    guard let imageData = image.jpegData(compressionQuality: 0.7) else {
        print("Failed to convert image to data")
        return nil
    }
    
    let storageRef = storage.reference().child("images/\(locationId.uuidString).jpg")
    
    return await withCheckedContinuation { continuation in
        storageRef.putData(imageData, metadata: nil) { metadata, error in
            if let error = error {
                print("Error uploading image: \(error.localizedDescription)")
                continuation.resume(returning: nil)
                return
            }
            
            storageRef.downloadURL { url, error in
                if let error = error {
                    print("Error getting download URL: \(error.localizedDescription)")
                    continuation.resume(returning: nil)
                    return
                }
                
                if let downloadURL = url {
                    print("Image uploaded successfully: \(downloadURL.absoluteString)")
                    continuation.resume(returning: downloadURL.absoluteString)
                } else {
                    continuation.resume(returning: nil)
                }
            }
        }
    }
}

func startListener(viewModel: LocationViewModel) {
    listener = db.collection("locations")
        .addSnapshotListener { querySnapshot, error in
            guard let documents = querySnapshot?.documents else {
                 print("Error fetching documents: \(error!)")
                return
            }
            var parsedLocations = [LocationData]()
            for document in documents {
                let id = document.documentID
                let data = document.data()
                let name = data["name"] as? String ?? ""
                let latitude = data["latitude"] as? Double ?? 0.0   
                let longitude = data["longitude"] as? Double ?? 0.0
                let timestamp = data["date"] as? Timestamp
                let date = timestamp?.dateValue() ?? Date()
                let imageUrl = data["imageUrl"] as? String
                
                let item = LocationData(
                    id: UUID(uuidString: id) ?? UUID(), 
                    name: name, 
                    latitude: latitude, 
                    longitude: longitude, 
                    date: date,
                    imageUrl: imageUrl
                )
                parsedLocations.append(item)
            }
            print("started listening")
            print("Read \(parsedLocations.count) locations from Firestore")
            Task { @MainActor in 
                viewModel.locations = parsedLocations
            }
        }
}

func stopListener() {
    if let l = listener {
        l.remove()
    }
    print("stopped listening")
}

func deleteLocation(location: LocationData) async {
    do {
        try await db.collection("locations").document(location.id.uuidString).delete()
        
        // Delete the image if it exists
        if let imageUrl = location.imageUrl {
            let storageRef = storage.reference(forURL: imageUrl)
            try await storageRef.delete()
            print("Image deleted successfully")
        }
        
        print("Location deleted successfully")
    } catch {
        print("Error deleting location: \(error)")
    }
}
```


## Calling the google places api
This code below calls the google places api and returns a list of places nearby.
In my implementation I only use the first item in the list as that is the closest place to your location.

### This code would be inside of your view, called by an action.
```swift
private func fetchNearbyPlace(location: CLLocation) async -> (String?, String?) {
        return await withCheckedContinuation { continuation in
            let circularLocationRestriction = GMSPlaceCircularLocationOption(
                CLLocationCoordinate2DMake(location.coordinate.latitude, location.coordinate.longitude),
                30
            )
            let placeProperties = [GMSPlaceProperty.name, GMSPlaceProperty.photos].map { $0.rawValue }
            let request = GMSPlaceSearchNearbyRequest(
                locationRestriction: circularLocationRestriction,
                placeProperties: placeProperties
            )
            
            GMSPlacesClient.shared().searchNearby(with: request) { results, error in
                if let error = error {
                    print("Error searching nearby places: \(error.localizedDescription)")
                    continuation.resume(returning: (nil, nil))
                    return
                }
                
                DispatchQueue.main.async {
                    self.placeResults = results ?? []
                }

                // Get the first photo metadata if available
                if let photoMetadata = results?.first?.photos?.first {
                    print("Found photo metadata, fetching photo...")
                    let fetchPhotoRequest = GMSFetchPhotoRequest(photoMetadata: photoMetadata, maxSize: CGSizeMake(4800, 4800))
                    GMSPlacesClient.shared().fetchPhoto(with: fetchPhotoRequest, callback: {
                        (photoImage: UIImage?, error: Error?) in
                        if let error = error {
                            print("Error fetching photo: \(error.localizedDescription)")
                            continuation.resume(returning: (results?.first?.name, nil))
                            return
                        }
                        
                        guard let photoImage = photoImage else {
                            print("No photo returned from Google Places")
                            continuation.resume(returning: (results?.first?.name, nil))
                            return
                        }
                        
                        print("Successfully fetched photo of size: \(photoImage.size)")
                        DispatchQueue.main.async {
                            self.currentPhoto = photoImage
                        }
                        
                        continuation.resume(returning: (results?.first?.name, nil))
                    })
                } else {
                    print("No photo metadata available for this place")
                    continuation.resume(returning: (results?.first?.name, nil))
                }
            }
        }
    }
```



## Using FireBaseHelper functions to save a location to firebase

### This calls the function listed above and saves the location returned into your firebase.

```swift
private func saveLocationWithImage(location: CLLocation) async {
        let (placeName, _) = await fetchNearbyPlace(location: location)
        let locationUUID = UUID()
        let tempLocation = LocationData(
            id: locationUUID, 
            name: placeName, 
            latitude: location.coordinate.latitude, 
            longitude: location.coordinate.longitude, 
            date: Date(),
            imageUrl: imageUrl
        )
        await addLocation(location: tempLocation)
}
```


## Retrieving your locations from FireBase



You need to import your LocationViewModel which has your listed data.

```swift
    @EnvironmentObject var viewModel: LocationViewModel
```

The code below accesses the list of saved LocationData items stored in your viewModel

```swift
            List {
                ForEach(viewModel.locations) { locationItem in
                       Text(locationItem.name ?? "error getting name")
                       Text("Date: \(formatDate(locationItem.date))")
                }
            }

```

Following these steps should get you a functional Xcode app that gets your location data, stores it in firebase, and is callable. 
Thanks :)