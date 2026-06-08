**WWDC 21 Meet async/await in Swift **  
  
URL: [https://developer.apple.com/videos/play/wwdc2021/10132/](https://developer.apple.com/videos/play/wwdc2021/10132/)  
  
**The Problem: Completion Handlers are Error-Prone**  
Before async/await, fetching a thumbnail required deeply nested completion handlers. Here's the old approach — notice how easy it is to forget to call the completion handler on every exit path:  
  
  
// ❌ OLD WAY: Completion handler version (~20 lines, 5 places for subtle bugs)  
```
func fetchThumbnail(for id: String, completion: @escaping (UIImage?, Error?) -> Void) {
    let request = thumbnailURLRequest(for: id)
    
    URLSession.shared.dataTask(with: request) { data, response, error in
        if let error = error {
            completion(nil, error)
            return
        }
        guard let data = data else {
            completion(nil, SomeError.noData) // easy to forget!
            return
        }
        guard let image = UIImage(data: data) else {
            completion(nil, SomeError.badImage) // easy to forget!
            return
        }
        image.prepareThumbnail(of: CGSize(width: 40, height: 40)) { thumbnail in
            guard let thumbnail = thumbnail else {
                completion(nil, SomeError.noThumbnail) // easy to forget!
                return
            }
            completion(thumbnail, nil)
        }
    }.resume()
}

```
**Problems with completion handlers:**  
* Swift can't enforce that the completion handler is always called  
* Control flow is non-linear and hard to follow  
* Error handling is manual and repetitive  
* The thread model is implicit and confusing  
  
**The Solution: async/await (~6 lines, straight-line code)**  
  
  
swift  
// ✅ NEW WAY: async/await version  
```
func fetchThumbnail(for id: String) async throws -> UIImage {
    let request = thumbnailURLRequest(for: id)
    let (data, response) = try await URLSession.shared.data(for: request)
    guard (response as? HTTPURLResponse)?.statusCode == 200 else {
        throw SomeError.badServerResponse
    }
    guard let image = UIImage(data: data) else {
        throw SomeError.badImage
    }
    return await image.thumbnail // async property!
}

```
  
**Benefits:**  
* Swift *enforces* that a value is returned or an error is thrown — no silent failures  
* Control flow reads top to bottom, like synchronous code  
* Error handling uses native throws / try  
* Half the lines, zero ambiguity  
  
**Async Properties and Initializers**  
It's not just functions — properties and initializers can also be ****async****:  
  
  
swift  
```
// Async read-only property (must have explicit getter, no setter)
extension UIImage {
    var thumbnail: UIImage? {
        get async {
            let size = CGSize(width: 40, height: 40)
            return await self.byPreparingThumbnail(ofSize: size)
        }
    }
}

```
  
```
// Async initializer example
extension UIImage {
    init(url: URL) async throws {
        let (data, _) = try await URLSession.shared.data(from: url)
        guard let image = UIImage(data: data) else {
            throw SomeError.badImage
        }
        self = image
    }
}

```
**Rule:** Only read-only properties can be ****async****. If both ****async**** and ****throws****, the order is ****async throws****.  
  
**How Suspension Works**  
When an ****async**** function hits ****await****, it **suspends** — it gives the thread back to the system. The thread is free to do other work. When the awaited result is ready, the system **resumes** the function (possibly on a different thread).  
  
  
swift  
```
func fetchThumbnail(for id: String) async throws -> UIImage {
    let request = thumbnailURLRequest(for: id) // ← runs normally, no suspension

    // ↓ Function SUSPENDS here. Thread is freed for other work.
    let (data, _) = try await URLSession.shared.data(for: request)
    // ↑ Function RESUMES here when download completes.

    guard let image = UIImage(data: data) else { throw SomeError.badImage }

    // ↓ Function SUSPENDS again while thumbnail renders.
    return await image.thumbnail
    // ↑ Function RESUMES and returns the final image.
}

```
**Key insight:** ****await**** doesn't mean "pause forever" — it means "the thread is not blocked; the system can do other work here."  
  
**async/await in for loops (AsyncSequence)**  
  
  
```
swift
// Iterating over an async sequence
func processImages(from urls: [URL]) async throws {
    for try await image in ImageDownloader(urls: urls) {
        // Each iteration may suspend waiting for the next image
        display(image)
    }
}

```
  
**Testing async code — XCTest supports it natively**  
No more ****XCTestExpectation**** boilerplate:  
  
  
swift  
```
// ❌ OLD: Testing with expectations
func testFetchThumbnail() {
    let expectation = XCTestExpectation(description: "thumbnail")
    fetchThumbnail(for: "test") { image, error in
        XCTAssertNotNil(image)
        expectation.fulfill()
    }
    wait(for: [expectation], timeout: 5.0)
}

```
  
```
// ✅ NEW: async test functions work out of the box
func testFetchThumbnail() async throws {
    let image = try await fetchThumbnail(for: "test")
    XCTAssertEqual(image.size.width, 40)
}

```
  
**Bridging sync → async: calling async code from sync contexts**  
SwiftUI's ****onAppear**** is synchronous, so you need a ****Task**** to bridge into async:  
  
  
```
struct ImageCell: View {
    let post: Post
    @StateObject var viewModel: ViewModel

    var body: some View {
        Image(uiImage: viewModel.thumbnail ?? placeholder)
            .onAppear {
                // ❌ Can't call async directly in a sync closure
                // viewModel.fetchThumbnail(for: post.id) — ERROR

                // ✅ Wrap in Task to bridge sync → async
                Task {
                    try? await viewModel.fetchThumbnail(for: post.id)
                }
            }
    }
}

```
****Task { }**** packages async work and sends it to the system for immediate execution — equivalent to ****DispatchQueue.global().async { }**** but for the async world.  
  
**Bridging async → sync: wrapping old callback APIs with continuations**  
When you need to wrap an old completion-handler API to make it ****async****:  
  
  
  
```
// Wrapping a callback-based API into async
func fetchLegacyData(for id: String) async throws -> Data {
    return try await withCheckedThrowingContinuation { continuation in
        legacyDataTask(id: id) { data, error in
            if let error = error {
                continuation.resume(throwing: error)
            } else if let data = data {
                continuation.resume(returning: data)
            } else {
                continuation.resume(throwing: SomeError.unknown)
            }
        }
    }
}

```
  
**Key Rules to Remember**  

| Concept | Rule |
| ----------------------- | ------------------------------------------------------------- |
| async keyword | Goes before throws, or before -> if no throw |
| await keyword | Required at every call site of an async function |
| Suspension | Thread is freed — app state can change between await lines |
| Resumption | May happen on a different thread than where it suspended |
| Async properties | Read-only only; require explicit get async |
| Testing | Just mark the test async throws — no expectations needed |
| Sync → Async bridge | Wrap in Task { } |
| Callback → Async bridge | Use withCheckedContinuation / withCheckedThrowingContinuation |
  
