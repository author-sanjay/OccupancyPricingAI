# Occuancy Pricing AI

Occupancy Pricing AI is an AI-powered system for predicting meeting defaults and dynamically pricing coworking rooms based on usage trends and predicted demand. It leverages historical meeting data and room features to optimize room allocation, pricing, and operational efficiency.


## Features

- ### Meeting Default Prediction

    Predicts whether a user will start and end their meeting on time.

- ### Uses historical user behavior and meeting patterns.

  Returns probability of default, helping with scheduling and notifications.

- ### Dynamic Room Pricing

  Calculates daily room prices based on:

- ### Historical occupancy trends.

  Back-to-back bookings.

- ### Room features (HDMI, Projector, AC, VGA, etc.).

  Adjusts prices in real-time based on predicted demand for the next booking.

- ### Data Visualization

  Charts for:
  - Room occupancy trends.
  - User meeting behavior (early/late start/end, default rate).

- ### Customizable
  Room price calculations can be adjusted using base price, feature weights, and min/max price bounds.

- ### Works with new rooms added dynamically.

## Technologies Used

- Python 3.x

- Pandas, NumPy

- Scikit-learn (RandomForestClassifier)

- Matplotlib / Seaborn (visualizations)

- Jupyter Notebook (analysis)

## Future Enhancements

- Real-time room booking updates and dynamic pricing adjustment after each meeting.

- Integration with calendar APIs (Google Calendar, Outlook).

- User-specific nudges to reduce meeting default rates.

- Predictive pricing for seasonal trends and peak hours.

### License

MIT License – free to use, modify, and distribute.
