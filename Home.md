# Lab 9 – Python and AI
By: Ada Lasley and Allison Lundy
Submitted 
# Introduction

In this lab, our goal was to see how LLM AI can be used to create code for a specific purpose. Given two water quality databases, our end goal in this lab was to create an interactive map where a user can select two water quality parameters and the Streamlit app will spit out a graph showing the parameters at the location over time and edit the map to show the locations where these parameters are met. In order to do this using AI, we first had to instruct it to create functions that allowed the code to read the necessary information from these databases and then give it the information it needed to write the Streamlit app code. 

# Methods/Tests
This lab was broken into three separate parts. One part was to pinpoint locations, another was to extract specific data based on prompting, and the last was take the first two parts and combine them into a working Streamlit app. In all parts our method was to prompt an AI chat bot (chatGPT, google gemini, or GitHub chat) with the wording of the lab manual for an initial code. We would then put the output of code into Google Colab/GitHub for the Streamlit app and determine the errors in code or output. We cycled through this step multiple times until the outcome matched the expectations of the lab. We also varied in formality of language used with the AI models. 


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

Next, our goal was to use AI to generate the code for a Streamlit app that would use the previous two functions to create an interactive map where a user could input 2 water parameters and a range and receive a graph and map representation of sites meeting those parameters. Here are the prompts used:


| |Prompt Attempt |
|--- |--- |
| Goal | Get a baseline code for the Streamlit app |
| Model| GPT-5-mini |
| Prompt | n this section your goal is to develop a Streamlit app that allows the user to upload both databases used in Part 1 and 2, to search for a characteristic in the databases. Once a characteristic has been selected you should be able to define the range of values and dates that you want to show. After modifying the ranges, update the map showing the location of the stations with the characteristic within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown. Link the datapoints in the graph with lines. Give me code to complete this task that I can use on a streamlit app. |


| |Prompt Attempt |
|--- |--- |
| Goal | Resolve this error message |
| Model| GPT-5-mini |
| Prompt | I got this error:ValueError: NaTType does not support timetuple and RangeError: values={[NaN,NaN]} needs to be sorted when allowOverlap={false} |


| |Prompt Attempt |
|--- |--- |
| Goal | The graph that was displayed looked wrong, resolve that. |
| Model| GPT-5-mini |
| Prompt | why does the graph look so incorrect. it displays multiple values for the same location at the same time |


| |Prompt Attempt |
|--- |--- |
| Goal | Label axes and make the picker list alphabetical |
| Model| GPT-5-mini |
| Prompt | OK awesome thats so good! Can you change it to have axes labeled and make the selection for characteristics categorized alphabetically? Give me the code all in one again. Thanks! |

Here is the finished app code that gave a working app:

```python
import streamlit as st
import pandas as pd
import plotly.express as px
import folium
from streamlit_folium import st_folium
# -----------------------------
# App Title
# -----------------------------
st.title("Water Quality Analysis Dashboard")

# -----------------------------
# Upload Files
# -----------------------------
st.sidebar.header("Upload Data")

file1 = st.sidebar.file_uploader("Upload Database (Part 1)", type=["csv"])
file2 = st.sidebar.file_uploader("Upload Database (Part 2)", type=["csv"])

# -----------------------------
# Load Data
# -----------------------------
def load_data(file):
df = pd.read_csv(file)
if 'ActivityStartDate' in df.columns:
df['ActivityStartDate'] = pd.to_datetime(df['ActivityStartDate'], errors='coerce')
if 'ResultMeasureValue' in df.columns:
df['ResultMeasureValue'] = pd.to_numeric(df['ResultMeasureValue'], errors='coerce')
return df

if file1 and file2:
df1 = load_data(file1)
df2 = load_data(file2)

# Merge datasets on MonitoringLocationIdentifier
# Determine which file is which based on column names
if 'CharacteristicName' in df1.columns:
# df1 is narrowresult, df2 is station
df = df1.merge(df2, on='MonitoringLocationIdentifier', how='left')
else:
# df1 is station, df2 is narrowresult
df = df2.merge(df1, on='MonitoringLocationIdentifier', how='left')

# -----------------------------
# Sidebar Filters
# -----------------------------
st.sidebar.header("Filters")

# Select characteristic
characteristics = df['CharacteristicName'].dropna().unique()
selected_char = st.sidebar.selectbox("Select Characteristic", characteristics)

# Filter by characteristic
df_filtered = df[df['CharacteristicName'] == selected_char]

# Value range filter
min_val = float(df_filtered['ResultMeasureValue'].min())
max_val = float(df_filtered['ResultMeasureValue'].max())

value_range = st.sidebar.slider(
"Select Value Range",
min_val,
max_val,
(min_val, max_val)
)

df_filtered = df_filtered[
(df_filtered['ResultMeasureValue'] >= value_range[0]) &
(df_filtered['ResultMeasureValue'] <= value_range[1])
]

# Date range filter
min_date = df_filtered['ActivityStartDate'].min()
max_date = df_filtered['ActivityStartDate'].max()

date_range = st.sidebar.date_input(
"Select Date Range",
[min_date, max_date]
)

if len(date_range) == 2:
df_filtered = df_filtered[
(df_filtered['ActivityStartDate'] >= pd.to_datetime(date_range[0])) &
(df_filtered['ActivityStartDate'] <= pd.to_datetime(date_range[1]))
]

# -----------------------------
# Map
# -----------------------------
st.subheader("Station Locations")

if not df_filtered.empty:
# Remove rows with missing coordinates
df_map = df_filtered.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure'])
if not df_map.empty:
center_lat = df_map['LatitudeMeasure'].mean()
center_lon = df_map['LongitudeMeasure'].mean()

m = folium.Map(location=[center_lat, center_lon], zoom_start=6)

for _, row in df_map.iterrows():
folium.Marker(
location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
popup=row['MonitoringLocationIdentifier']
).add_to(m)

st_folium(m, width=700, height=500)
else:
st.warning("No valid location data for the selected filters.")

else:
st.warning("No data matches the selected filters.")

# -----------------------------
# Trend Plot
# -----------------------------
st.subheader("Trend Over Time")

if not df_filtered.empty:
# Remove rows with missing or non-numeric values and exclude zeros
df_trend = df_filtered.dropna(subset=['ActivityStartDate', 'ResultMeasureValue'])
df_trend = df_trend[df_trend['ResultMeasureValue'] != 0]
# Remove duplicate entries for same location on same date (keep first)
df_trend = df_trend.drop_duplicates(subset=['ActivityStartDate', 'MonitoringLocationIdentifier'], keep='first')
# Sort by date for chronological plotting
df_trend = df_trend.sort_values('ActivityStartDate')

if not df_trend.empty:
fig = px.line(
df_trend,
x="ActivityStartDate",
y="ResultMeasureValue",
color="MonitoringLocationIdentifier",
title=f"{selected_char} Over Time",
markers=True,
labels={
"ActivityStartDate": "Date",
"ResultMeasureValue": "Value",
"MonitoringLocationIdentifier": "Site"
}
)
# Linear connections with y-axis starting at -30
fig.update_traces(mode='lines+markers', line=dict(shape='linear'))
fig.update_yaxes(range=[-30, None])

st.plotly_chart(fig, use_container_width=True)
else:
st.warning("No valid numeric data for the selected filters.")

else:
st.info("Please upload both datasets to begin.")
```

Using this code, we obtained an app that worked as required. 

# Discussion
This lab had one of the most intriguing processes of the semester to us. One of us had no experience with LLM AI and the other had an average amount. There was a lot of conversation on how to properly prompt a model to give us the output we need, some of which came from this background difference. Terminology and directness were the two most obvious aspects we had to remind ourselves of through the lab. Technical terminology and very non technical terminology got us very different outputs. Throughout the prompts this language change can be seen. It also changed heavily with frustration. The more that the LLM did not output what was expected, the shorter tone we adopted. We also discussed the fact that some of the LLMs we used had already been used on the computer, so it could have been more "trained" to certain tones of shortness/informal terminology.  

All in all, this lab was exceptionally interesting, and we feel it's content will be beyond beneficial to our future coding endeavors. Whether we see it in our semester project or careers in general, we know that AI is only continuing to grow!

# Conclusion
Over all, we were able to use LLM AI to obtain an end result of a functional Streamlit app. After using the AI to generate python functions that could access these datasets to read the needed equipment, we were able to use it to generate the code that would create an interactive map where the user can select different water parameters to observe. 