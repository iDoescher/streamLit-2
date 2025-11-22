
import pandas as pd
import streamlit as st
import time
from openai import OpenAI

apiKey = st.text_input("Enter your key:")
client = OpenAI(
  api_key= apiKey
)

#Set Title
st.set_page_config(
    page_title="Store Analysis",
    layout="wide"
)
st.title("Store Potential Loss Analysis")
st.text("Web app for metric analysis within stores")


file = st.file_uploader("Upload Service File Here")
#Read in Data Set
if file is not None:
    df = pd.read_excel(file,header=1)

    #Covert Date to actual Date, used for grouping
    df['Date'] = pd.to_datetime(df['Date'])

    #Set Index
    dfIndexed = df.set_index(['Date'])

    #Remove the "total" at the end
    dfIndexedF = dfIndexed.iloc[:-1]

    #Sort reverse so most recent entries at top
    dfIndexedF = dfIndexedF.sort_index(ascending=False)


    #Sidebar for selecting stores
    location = list(dfIndexedF['Loc'].unique())

    st.sidebar.header("Store Location")
    selectedLocation = st.sidebar.selectbox("Select Store", location)


    #Set Sidebar for thresholds
    st.sidebar.header("Thresholds")
    tRedBeforeThreshold = st.sidebar.number_input("T-Red Before Threshold", min_value=0, value=0, step=1)
    tRedAfterThreshold = st.sidebar.number_input("T-Red After Threshold", min_value=0, value=50, step=1)
    totalOrderPromoThreshold = st.sidebar.number_input("Total Order Promo Threshold", min_value=0, value=50, step=1)
    managerFoodPerDayThreshold = st.sidebar.number_input("Manager Food Per Day Threshold", min_value=0, value=50, step=1)
    employeeFoodPerDayThreshold = st.sidebar.number_input("Employee Food Per Day Threshold", min_value=0, value=50, step=1)
    posOverringsThreshold = st.sidebar.number_input("POS Overrings Threshold", min_value=0, value=50, step=1)
    manualOverringsThreshold = st.sidebar.number_input("Manual Overrings Threshold", min_value=0, value=50, step=1)
    cashRefundsThreshold = st.sidebar.number_input("Cash Refunds Threshold", min_value=0, value=50, step=1)
    #cashlessRefundsThreshold = st.sidebar.number_input("Cashless Refunds Threshold", min_value=0, value=50, step=1)

    #Apply Thresholds
    dfIndexedF["Over Expected T-Red Before"] = (dfIndexedF["T-Red Before Amt"] - tRedBeforeThreshold).clip(lower=0)
    dfIndexedF["Over Expected T-Red After"] = (dfIndexedF["T-Red After Amt"] - tRedAfterThreshold).clip(lower=0)
    dfIndexedF["Over Expected Promo"] = (dfIndexedF["Promo Amt"] - totalOrderPromoThreshold).clip(lower=0)
    dfIndexedF["Over Expected Manager Meal"] = (dfIndexedF["Manager Meal Amt"] - managerFoodPerDayThreshold).clip(lower=0)
    dfIndexedF["Over Expected Employee Meal"] = (dfIndexedF["Emp Meal Amt"] - employeeFoodPerDayThreshold).clip(lower=0)
    dfIndexedF["Over Expected POS Overrings"] = (dfIndexedF["POS Overrings Amt"] - posOverringsThreshold).clip(lower=0)
    dfIndexedF["Over Expected Manual Refund"] = (dfIndexedF["Manual Refund/Overring Amt"] - manualOverringsThreshold).clip(lower=0)
    dfIndexedF["Over Expected Cash Refund"] = (dfIndexedF["Cash Refund Amt"] - cashRefundsThreshold).clip(lower=0)
    #dfIndexedF["Over Expected Cashless Refund"] = (dfIndexedF["T-Red Before Amt"] - cashlessRefundsThreshold).clip(lower=0)
    #No Cashless Amt in df

    #create a col list to sum
    sumColList = ["Over Expected T-Red Before",
                  "Over Expected T-Red After",
                  "Over Expected Promo",
                  "Over Expected Manager Meal",
                "Over Expected Employee Meal",
                "Over Expected POS Overrings",
                "Over Expected Manual Refund",
                "Over Expected Cash Refund"
                ]


    #Create a sum of overexpected values
    dfIndexedF["Overexpected Sum"] = dfIndexedF[sumColList].sum(axis=1)


    #Make Presented Df/Df for calculations the selected one
    filtered_df = dfIndexedF.loc[dfIndexedF['Loc'] == selectedLocation]



    #Call df
    filtered_df



    #Get Daily Result Data
    dailyResult = filtered_df.head(1)

    #Variables to reference in text
    dailyOverTREDBefore = dailyResult["Over Expected T-Red Before"].iloc[0]
    dailyOverTREDAfter = dailyResult["Over Expected T-Red After"].iloc[0]
    dailyOverPromo = dailyResult["Over Expected Promo"].iloc[0]
    dailyOverManMeal = dailyResult["Over Expected Manager Meal"].iloc[0]
    dailyOverEmpMeal = dailyResult["Over Expected Employee Meal"].iloc[0]
    dailyOverPOS = dailyResult["Over Expected POS Overrings"].iloc[0]
    dailyOverManPOS = dailyResult["Over Expected Manual Refund"].iloc[0]
    dailyOverCashRefund = dailyResult["Over Expected Cash Refund"].iloc[0]
    dailyOverSum = dailyResult["Overexpected Sum"].iloc[0]



    #Get Weekly Result Data
    weeklyResult = filtered_df.head(7)
    weeklyOver = weeklyResult['Overexpected Sum'].sum()




    #Get 3 Cols that have the highest values


    def get_top3_string(df):
        """
        Given a pandas dataframe, returns the first row's top 3 numeric column names as a string.
        Also adds a 'top3_string' column to the dataframe with all rows' top 3 column names.
    
        Parameters:
            df (pd.DataFrame): Input dataframe
        
        Returns:
            top3_string_first_row (str): Top 3 column names in first row, formatted as "col1, col2, col3"
            df (pd.DataFrame): Copy of the dataframe with 'top3_string' column added
        """
        df = df.copy()
    
        # Keep only numeric columns
        numeric_df = df.select_dtypes(include=['number'])
    
        # Get top 3 column names per row
        top3 = numeric_df.apply(lambda row: row.nlargest(3).index.tolist(), axis=1)
    
        # Convert to "col1, col2, col3" format
        df["top3_string"] = top3.apply(lambda x: ", ".join(x))
    
    # Return first row's top3 string
        top3_string_first_row = df.loc[df.index[0], "top3_string"]
    
        return top3_string_first_row

    dailyTop3 = get_top3_string(dailyResult)
    weekTop3 = get_top3_string(weeklyResult)


#df = filtered_df.copy()
# Only keep numeric columns for ranking
#numeric_df = df.select_dtypes(include=['number'])
# Get top 3 column names per row
#top3 = numeric_df.apply(lambda row: row.nlargest(3).index.tolist(), axis=1)
# Convert to "A, B, C" format
#df["top3_string"] = top3.apply(lambda x: ", ".join(x))
#top3String = df.loc[df.index[0], "top3_string"]




#Output Text for User
#dailyTextOutput = "The total is " + dailyOverPOS
    storeString = f"Store {selectedLocation}"
    output_text1 = f" over expected daily sum is {dailyOverSum}."
    output_text2 = f" The Top 3 Contributors are {dailyTop3}."


    weeklyText = f"Last 7 Days {selectedLocation}"
    weeklyText2 = f" is {weeklyOver} over expected sum"
    weeklyText3 = f" The Top 3 Contributors are {weekTop3}."



#Typewriter function
    def typewriter(text, speed=0.05):
        placeholder = st.empty()
        typed = ""
        for char in text:
            typed += char
            placeholder.write(typed)
            time.sleep(speed)



#Text printing
    typewriter(storeString + output_text1 + output_text2)
    typewriter(weeklyText + weeklyText2 + weeklyText3)


    if st.button("Analyze Recommendations"):
            with st.spinner("Processing..."):
                prompt = f"The top 3 worst performing metrics for today are: {dailyTop3}. What recommendations can you give for next steps based on these?"
                # Construct explanation prompt
                # Send to GPT
                response = client.chat.completions.create(
                    model="gpt-5",  #gpt-5 or "gpt-5-mini" for faster/cheaper
                    messages=[
                       {"role": "system", "content": "You are an analytics assistant for a McDonalds franchise, keep your recommendations brief but clear"},
                        {"role": "user", "content": prompt}
                    ]
                )
                ranAnalysis = (response.choices[0].message.content)
            st.success(ranAnalysis)



