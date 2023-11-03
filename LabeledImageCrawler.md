## About
Welcome to the LabeledImageCrawler wiki!  
  
The demand for reliable, extensive image datasets to train large language models (LLMs) and other substantial models is on the rise. In response to this pressing need, I would like to design and develop a multithreaded web crawler, built on Java, with the primary goal of amassing a comprehensive image dataset tagged with specific labels or keywords.

## Topology
![Labeled Image Crawler](https://github.com/EdenWuyifan/LabeledImageCrawler/assets/43869961/6524c13e-deed-402e-a7bb-602b5aba3bb3)
  
The server is architected as a master-slaves threaded server. It operates by having a master thread responsible for aggregating the URLs gathered by the worker threads. These URLs are added to a queue structured in a breadth-first search (BFS) fashion. Subsequently, they are dequeued and distributed among the slave threads. It is paramount to be diligent in addressing concurrency issues in this aspect of the design.
  
On the UI/client side, it serves as a versatile tool for inputting initial parameters, visualizing the progression of the search, and retrieving the stored image data entries obtained through web crawling.
  
## Designing Criteria
  
### User Interface
- Use a GUI framework like JavaFX or Swing to create a user-friendly interface.
- The UI should allow users to input keywords, start the crawling process, view progress, and access search results.

### Web Crawlers
- Create a web crawler component responsible for fetching web pages.
- Use libraries like Apache HttpClient or Java's built-in URL and HttpURLConnection for web requests.
- Implement filters that can filter image urls, filter image by keywords, and downloading image files.
- The crawler class should also be able to filter other web urls and notice the master thread.

### Database
- Use a relational database like MySQL, PostgreSQL, or SQLite to store and retrieve search results.
- Create a table to store information about the web pages, images, and their associations with keywords.

### Server
- Create a server component that handles communication with clients.
- The server should be multithreaded to handle multiple client connections concurrently.

### Multithreading
- Use Java's ExecutorService or ThreadPoolExecutor to manage a thread pool for concurrent crawling, image extraction, and database operations.
- Ensure thread safety when accessing shared resources like the database.

### Concurrency and Synchronization
- Implement proper synchronization mechanisms to manage shared resources like the database and avoid data corruption.
- Use locks, semaphores, or other concurrency control mechanisms where necessary.