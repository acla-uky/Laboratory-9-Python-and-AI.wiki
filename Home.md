# Lab 9 – Python and AI
By: Ada Lasley and Allison Lundy
Submitted 
# Introduction


# Methods/Tests



# Results

For part 1, our goal was to use the pandas Python library to access a .csv file downloaded from
USGS and generate a map with the location of all the stations in the database. As part of the lab, we were required to use AI in order to create the code for this task. The following is a list of the prompts that we used in order to obtain the final AI-generated code block to create the map:

| |Prompt Attempt |
|--- |--- |
| Goal | Initial prompt to get some base code to copy and paste into Google Colab |
| Model| GPT 5.3 |
| Prompt | generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition. I am needing to do this on google colab with a file on my computer. How do i do that |

| |Prompt Attempt |
|--- |--- |
| Goal | This was in order to refine its first response in order to clarify the file name and type. |
| Model| GPT 5.3 |
| Prompt | I am using a file named station.csv |

| |Prompt Attempt |
|--- |--- |
| Goal | Colab was giving us an Invalid Syntax error and we were prompted to let it to explain the error and make fixes to the code. |
| Model| Gemini 2.5 Flash |
| Prompt | Please explain this error: SyntaxError: Invalid Syntax |

| |Prompt Attempt |
|--- |--- |
| Goal | Colab was giving us a FileNotFound error, and similarly to last time, we allowed Gemini to make fixes to the code. |
| Model| Gemini 2.5 Flash |
| Prompt | Please explain this error: FileNotFoundError: [Errno2] No such file or directory: ‘your_file.csv’ |

| |Prompt Attempt |
|--- |--- |
| Goal | We were experiencing an error where the heading names did not align with the strings it was searching for, and just as before we had Gemini explain the error and fix the code. |
| Model| Gemini 2.5 Flash |
| Prompt | Please explain this error: KeyError: “None of [Index([‘site_name’, ‘latitude’, ‘longitude’], dtype+’object’)] are in the [columns]” |

| |Prompt Attempt |
|--- |--- |
| Goal | To get the basic code for the map that pinpoints the location of the stations. |
| Model| GPT 5.3 |
| Prompt | I used the following and it worked: from google.colab import files uploaded = files.upload( ) import pandas as pd def get_unique_site_locations(file_path): df = pd.read_csv(file_path) print("Available columns in the CSV:", df.columns.tolist()) unique_sites = df[['MonitoringLocationName', 'LatitudeMeasure', 'longitudeMeasure']].drop_duplicates() return unique_sites sites = get_unique_site_locations("station (2).csv") print(sites) Now I need to create a map that pinpoints the location of every station in the database. What is the code for that part |

| |Prompt Attempt |
|--- |--- |
| Goal | We were having an issue with reading variable names and it turned out to be a case sensitivity issue with a variable name, so we had Gemini rename the problem variable. |
| Model| Gemini 2.5 Flash |
| Prompt | Please explain this error: KeyError: ‘longitudeMeasure’ |

| |Prompt Attempt |
|--- |--- |
| Goal | Get comments on each line  |
| Model| GPT 5.3 |
| Prompt | this is what worked: from google.colab import files uploaded = files.upload( ) ********************** import pandas as pd def get_unique_site_locations(file_path): df = pd.read_csv(file_path) print("Available columns in the CSV:", df.columns.tolist()) unique_sites = df[['MonitoringLocationName', 'LatitudeMeasure', 'LongitudeMeasure']].drop_duplicates() return unique_sites sites = get_unique_site_locations("station (2).csv") print(sites) ********************** !pip install folium ********************** import folium def create_station_map(sites_df): # Center map at average location center_lat = sites_df['LatitudeMeasure'].mean() center_lon = sites_df['LongitudeMeasure'].mean() m = folium.Map(location=[center_lat, center_lon], zoom_start=7) # Add markers for each station for _, row in sites_df.iterrows(): folium.Marker( location=[row['LatitudeMeasure'], row['LongitudeMeasure']], popup=row['MonitoringLocationName'] ).add_to(m) return m ********************** station_map = create_station_map(sites) station_map Document each line of code to explain what its purpose was, please! |

The end code for Part 1 ended up being:

```python
# Import tool that allows file uploads from your computer into Google Colab
from google.colab import files  

# Open a file picker so the user can upload their CSV file
uploaded = files.upload()  

# -----------------------------------------------------

# Import pandas library for working with tabular data (like CSV files)
import pandas as pd  

# Define a function that reads the CSV and extracts unique site locations
def get_unique_site_locations(file_path):  

   # Read the CSV file into a pandas DataFrame
    df = pd.read_csv(file_path)  

   # Print column names so we can verify what data is available
    print("Available columns in the CSV:", df.columns.tolist())  

   # Select only the columns we care about (site name and coordinates)
    # and remove duplicate rows so each site appears only once
    unique_sites = df[['MonitoringLocationName', 'LatitudeMeasure', 'LongitudeMeasure']].drop_duplicates()  

   # Return the cleaned dataset
    return unique_sites  

# Call the function using the uploaded file and store the result
sites = get_unique_site_locations("station (2).csv")  

# Print the resulting table of unique sites and their locations
print(sites)  

# -----------------------------------------------------

# Install the folium library, which is used to create interactive maps
!pip install folium  

# -----------------------------------------------------

# Import folium for map creation
import folium  

# Define a function that creates a map with markers for each station
def create_station_map(sites_df):  

   # Calculate the average latitude to center the map
    center_lat = sites_df['LatitudeMeasure'].mean()  

   # Calculate the average longitude to center the map
    center_lon = sites_df['LongitudeMeasure'].mean()  

   # Create a map object centered at the average location with a starting zoom level
    m = folium.Map(location=[center_lat, center_lon], zoom_start=7)  

   # Loop through each row (station) in the dataset
    for _, row in sites_df.iterrows():  

       # Add a marker to the map for each station
        folium.Marker(  

           # Set the marker location using latitude and longitude
            location=[row['LatitudeMeasure'], row['LongitudeMeasure']],  

           # Display the station name when the marker is clicked
            popup=row['MonitoringLocationName']  

       ).add_to(m)  # Add the marker to the map object  

   # Return the completed map
    return m  

# -----------------------------------------------------

# Create the map using the processed site data
station_map = create_station_map(sites)  

# Display the interactive map in the Colab output
station_map  
```
Using this code, we could generate a map of all of the stations.

For part 2 of the lab, our goal was to access a different database containing information on the results of water quality tests with an end result of a two-characteristic graph of measured values and time. The following is a list of the prompts that we used in order to obtain the final AI-generated code block to create the graphs:

| |Prompt Attempt |
|--- |--- |
| Goal | Generate initial code for accessing the database and plotting the results |
| Model| GPT 5.3 |
| Prompt | generate a Python function that accesses the database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time. Do this for a file titled "narrowresult.csv" |

| |Prompt Attempt |
|--- |--- |
| Goal | We were getting a FileNotFound error and we had Gemini explain why the file was not found. |
| Model| Gemini 2.5 Flash |
| Prompt | Please explain this error: FileNotFoundError:  |

| |Prompt Attempt |
|--- |--- |
| Goal | Get a code block that allows the user to upload the csv file. |
| Model| GPT 5.3 |
| Prompt | There is an issue on the second one where google colab doesnt recognize the file because i never uploaded it. Can you add a line that allows me to upload it like there was in the last scenario? |

| |Prompt Attempt |
|--- |--- |
| Goal | We were getting a KeyError and had Gemini explain the error |
| Model| Gemini 2.5 Flash |
| Prompt | Please explain this error: KeyError |

| |Prompt Attempt |
|--- |--- |
| Goal | Allow the function to take two inputs |
| Model|GPT 5.3  |
| Prompt | Modify the code such that you can ask for two characteristics at the same time. This is what worked: from google.colab import files uploaded = files.upload() import pandas as pd import matplotlib.pyplot as plt def plot_water_quality(file_path, characteristic): # Load the dataset df = pd.read_csv(file_path) # Print columns so you can verify names print("Available columns:", df.columns.tolist()) # Convert date column to datetime (adjust name if needed) df['ActivityStartDate'] = pd.to_datetime(df['ActivityStartDate'], errors='coerce') # Filter for the desired water quality characteristic filtered = df[df['CharacteristicName'] == characteristic] # Remove rows with missing values (important for plotting) filtered = filtered.dropna(subset=[ 'MonitoringLocationIdentifier', 'ActivityStartDate', 'ResultMeasureValue' ]) # Create the plot plt.figure(figsize=(12, 6)) # Group by site and plot each one separately for site, group in filtered.groupby('MonitoringLocationIdentifier'): group = group.sort_values('ActivityStartDate') plt.plot( group['ActivityStartDate'], group['ResultMeasureValue'], label=site ) # Labels and formatting plt.xlabel("Time") plt.ylabel("Measured Value") plt.title(f"{characteristic} Over Time by Site") plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left') # puts legend outside plt.xticks(rotation=45) plt.tight_layout() # Show the plot plt.show() plot_water_quality("narrowresult.csv", "Dissolved oxygen (DO)") |

| |Prompt Attempt |
|--- |--- |
| Goal | Get the graph to display our results in the plot in the format that we want. |
| Model| GPT 5.3 |
| Prompt | ok. I am wanting a singular chart that displays two lines (one per characteristic) per site. There should be an axis for the first characteristic on the left and an axis for the second on the right |


| |Prompt Attempt |
|--- |--- |
| Goal | Add a comment to every line of code |
| Model| GPT 5.3 |
| Prompt | this was beautiful! Can you comment every single line of code like you did last time |

The following is the end code that allowed for us to summon a graph of any two characteristics vs time:

```python
#Import the files module from Google Colab to allow file uploads from your computer
#from google.colab import files 
#Open a file picker so the user can upload their CSV file into the Colab environment
uploaded = files.upload() 
-----------------------------------------------------
#Import pandas for data manipulation and analysis (working with CSV data)
#import pandas as pd 
#Import matplotlib's pyplot module for creating plots and visualizations
#import matplotlib.pyplot as plt 
-----------------------------------------------------
#Define a function that plots water quality data for two characteristics
def plot_water_quality(file_path, char1, char2): 
# Read the CSV file into a pandas DataFrame
df = pd.read_csv(file_path)  

# Convert the ActivityStartDate column into datetime format for proper time plotting
# 'errors=coerce' turns invalid values into NaT (missing values)
df['ActivityStartDate'] = pd.to_datetime(df['ActivityStartDate'], errors='coerce')  

# Filter the dataset to include only the two selected characteristics
df = df[df['CharacteristicName'].isin([char1, char2])]  

# Remove rows that are missing important data needed for plotting
df = df.dropna(subset=[
    'MonitoringLocationIdentifier',  # site identifier
    'ActivityStartDate',             # time values
    'ResultMeasureValue'             # measured values
])  

# Create a figure and primary axis (ax1) for the first characteristic
fig, ax1 = plt.subplots(figsize=(12, 6))  

# Create a secondary y-axis that shares the same x-axis as ax1
ax2 = ax1.twinx()  

# Loop through the data grouped by each monitoring site
for site, site_group in df.groupby('MonitoringLocationIdentifier'):  
    
    # Extract and sort data for the first characteristic for this site
    group1 = site_group[site_group['CharacteristicName'] == char1].sort_values('ActivityStartDate')  
    
    # Extract and sort data for the second characteristic for this site
    group2 = site_group[site_group['CharacteristicName'] == char2].sort_values('ActivityStartDate')  
    
    # If data exists for the first characteristic, plot it
    if not group1.empty:  
        
        # Plot the first characteristic on the left y-axis with a solid line
        ax1.plot(
            group1['ActivityStartDate'],        # X-axis: time
            group1['ResultMeasureValue'],       # Y-axis: measured values
            linestyle='-',                      # Solid line style
            label=f"{site} - {char1}"           # Label for legend
        )  
    
    # If data exists for the second characteristic, plot it
    if not group2.empty:  
        
        # Plot the second characteristic on the right y-axis with a dashed line
        ax2.plot(
            group2['ActivityStartDate'],        # X-axis: time
            group2['ResultMeasureValue'],       # Y-axis: measured values
            linestyle='--',                     # Dashed line style
            label=f"{site} - {char2}"           # Label for legend
        )  

# Label the x-axis as time
ax1.set_xlabel("Time")  

# Label the left y-axis with the first characteristic name
ax1.set_ylabel(char1)  

# Label the right y-axis with the second characteristic name
ax2.set_ylabel(char2)  

# Set the overall title of the plot
plt.title(f"{char1} and {char2} Over Time by Site")  

# Retrieve line objects and labels from the first axis
lines1, labels1 = ax1.get_legend_handles_labels()  

# Retrieve line objects and labels from the second axis
lines2, labels2 = ax2.get_legend_handles_labels()  

# Combine both legends into a single legend placed outside the plot
ax1.legend(
    lines1 + lines2,                    # Combine line objects
    labels1 + labels2,                  # Combine labels
    bbox_to_anchor=(1.05, 1),           # Position legend outside plot
    loc='upper left'                    # Anchor point for legend
)  

# Rotate x-axis labels for better readability
plt.xticks(rotation=45)  

# Adjust layout so labels and legend fit without overlapping
plt.tight_layout()  

# Display the final plot
plt.show()  
 
-----------------------------------------------------
#Call the function with the CSV file and two characteristics of interest
plot_water_quality( "narrowresult.csv", # File name (must match uploaded file) "Dissolved oxygen (DO)", # First characteristic "Temperature, water" # Second characteristic )
```



| |Prompt Attempt |
|--- |--- |
| Goal |  |
| Model|  |
| Prompt |  |


| |Prompt Attempt |
|--- |--- |
| Goal |  |
| Model|  |
| Prompt |  |


| |Prompt Attempt |
|--- |--- |
| Goal |  |
| Model|  |
| Prompt |  |


| |Prompt Attempt |
|--- |--- |
| Goal |  |
| Model|  |
| Prompt |  |


| |Prompt Attempt |
|--- |--- |
| Goal |  |
| Model|  |
| Prompt |  |


| |Prompt Attempt |
|--- |--- |
| Goal |  |
| Model|  |
| Prompt |  |

# Discussion



# Conclusion

