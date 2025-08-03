## Process

### 1. 📥 Clone the Repository

> Open terminal app in the folder where you will download the code (Downloads) and type:
> 
> ```bash
> git clone https://github.com/igorp74/eCal.git
> cd eCal
> ```
   
### 2. 📦 Install dependencies
> Make sure Go is installed on your machine, then initialize app 
> ```bash
> go mod init ecal/app
> ```
>
> Now, we will add all necessary dependencies:
> ```bash
> go mod tidy
> ```

### 3. ⚙️ Build the application
> **Linux** environment
> ```bash
> go build -o ecal .
> sudo cp todo /usr/local/bin
> ```

> **Windows** environment
> ```bash
> go build -o ecal.exe .
> ```
>
> After build is done, either move executable into a folder on declared path, or add your path to the environment variable:
>
> ```bash
> setx /M PATH "%PATH%;<your-new-path>"
> ```


### 4. 🚀 Start the application
> ```bash
> ecal
> ```
