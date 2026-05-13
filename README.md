#group data by 'outlet location type' and calculate total sales for each location
sales_by_location =df1.groupby('Outlet Location Type')['Sales'].sum().reset_index()

#sort the data in descending order based on sales
sales_by_location=sales_by_location.sort_values('Sales',ascending=False)

#set the figure size (wider and shorter for better horizontal bar display)
plt.figure(figsize=(8,3))

#create a horizontal bar chart plot using seaborn
ax = sns.barplot(x='Sales',y='Outlet Location Type',data=sales_by_location)

#add title to the chart
plt.title('Total Sales by Outlet Location Type')

#label the x-axis
plt.xlabel('Total Sales')

#label the y-axis
plt.ylabel('Outlet Location Type')

#adjust the layout
plt.tight_layout()

#show the chart
plt.show()

