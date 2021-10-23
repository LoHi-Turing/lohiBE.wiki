## Location Endpoint

### <ins>Endpoint:</ins> `get /api/v1/location?location=`

  * Need: A valid city, street, or zip code in the uri

  * Example:

    * Request: `get /api/v1/location?location=80206`

    * Response:
      ```json
      {
        "data": {
          "id": null,
          "type": "location",
          "attributes": {
              "elevation": 5387,
              "humidity": 18,
              "location": "80206",
              "city": "Denver",
              "state": "CO"
          }
        }
      }
      ```

  * Error Response: Happens if location is not valid for API

    * Request: `get /api/v1/location?location=Colorado`

    * Example:
      ```json
      {
        "errors": {
          "status": "Not Valid",
          "message": "Location is not valid",
          "code": 404
        }
      }
      ```

## Recipe Endpoint

### <ins>Index Endpoint:</ins> `get /api/v1/recipe?elevation=`

  * Need: A valid elevation in feet in the uri

  * Example elevation below 5000 feet:

    * Request: `get /api/v1/recipe?elevation=1000`

    * Response:
      ```json
      {
        "data": [
        {
          "id": "1",
          "type": "recipe",
          "attributes": {
            "title": "Chocolate Chip Banana Bread",
            "description": [
              "Preheat the oven to 350ºF. Prepare a 9x5 baking pan by lining it with parchment or foil and lightly spraying with nonstick spray.",
              "Mash the bananas with a fork or whisk. Whisk in the sugar, egg, vanilla, and vegetable oil.",
              "Mix in the flour, baking powder, baking soda, cinnamon, and salt. The batter will be lumpy.",
              "Fold in the chocolate chips.",
              "Pour the batter into the prepared baking pan (top with more chocolate chips if you want). Bake for 55-60 minutes (start checking for doneness with a toothpick at 55 minutes). Let cool."
            ],
            "category": "Bread",
            "cook_time": "1 HOUR 5 MINUTES",
            "ingredients": [
              {
                "Overripe Bananas": "3-4 medium"
              },
              {
                "Sugar": ".75 cups"
              },
              ...
            ],
            "images": []
            }
          },
          ...
        ]
      }
      ```

  * Example elevation above 5000 feet:

    * Request: `get /api/v1/recipe?elevation=6000`

    * Response:
      ```json
      {
        "data": [
        {
          "id": "1",
          "type": "recipe",
          "attributes": {
            "title": "Chocolate Chip Banana Bread",
            "description": [
              "Preheat the oven to 350ºF. Prepare a 9x5 baking pan by lining it with parchment or foil and lightly spraying with nonstick spray.",
              "Mash the bananas with a fork or whisk. Whisk in the sugar, egg, vanilla, and vegetable oil.",
              "Mix in the flour, baking powder, baking soda, cinnamon, and salt. The batter will be lumpy.",
              "Fold in the chocolate chips.",
              "Pour the batter into the prepared baking pan (top with more chocolate chips if you want). Bake for 55-60 minutes (start checking for doneness with a toothpick at 55 minutes). Let cool."
            ],
            "category": "Bread",
            "cook_time": "1 HOUR 5 MINUTES",
            "ingredients": [
              {
                "Overripe Bananas": "3-4 medium"
              },
              {
                "Sugar": ".75 cups - 0.75 tablespoons"
              },
              ...
            ],
            "images": []
            }
          },
          ...
        ]
      }
      ```

  * Error Reponse:

    * Request: `get /api/v1/recipe?elevation=pie`

    * Response: Do not have one yet

### <ins>Post Endpoint:</ins> `post /api/v1/recipes`

* Need: The post request above with a json body formatted like the following:
  ```json
  {
    "recipe": {
      "title": "string",
      "description": [
        "description 1",
        "description 2",
        ...
      ],
      "category": "string",
      "cook_time": "string"
    },
    "ingredients": "object or array?" # Need to disuss how you can give us this data
  }
  ```