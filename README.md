# Patient Management System API

A FastAPI-based RESTful API for managing patient records, including their personal information, BMI calculations, and health status assessments.

## Features

- Create, Read, Update, and Delete (CRUD) operations for patient records
- Automatic BMI calculation based on height and weight
- Health status verdict (underweight, normal, obese) based on BMI
- Sort patients by various parameters (height, weight, BMI)
- Input validation and error handling
- JSON-based data persistence

## API Endpoints

- `GET /` - Welcome message
- `GET /about` - API description
- `GET /view` - View all patients
- `GET /patient/{patient_id}` - View specific patient
- `GET /sort` - Sort patients by height, weight, or BMI
- `POST /create` - Create new patient
- `PUT /edit/{patient_id}` - Update patient information
- `DELETE /delete/{patient_id}` - Delete patient record

## Patient Data Model

```python
class Patient:
    id: str
    name: str
    city: str
    age: int (0-120)
    gender: Literal['male', 'female', 'others']
    height: float (in meters)
    weight: float (in kilograms)
    bmi: float (computed)
    verdict: str (computed)
```

## Setup and Installation

1. Clone the repository
2. Create a virtual environment:
   ```bash
   python -m venv myenv
   source myenv/bin/activate  # On Windows: myenv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install fastapi uvicorn pydantic
   ```
4. Run the server:
   ```bash
   uvicorn main:app --reload
   ```

## Usage Examples

### Create a Patient
```bash
curl -X POST "http://localhost:8000/create" -H "Content-Type: application/json" -d '{
    "id": "P001",
    "name": "John Doe",
    "city": "New York",
    "age": 30,
    "gender": "male",
    "height": 1.75,
    "weight": 70
}'
```

### Get Patient Details
```bash
curl "http://localhost:8000/patient/P001"
```

### Sort Patients
```bash
curl "http://localhost:8000/sort?sort_by=bmi&order=desc"
```

## Error Handling

The API implements proper error handling for various scenarios:
- 404: Patient not found
- 400: Invalid input data
- 400: Patient already exists (during creation)

## Dependencies

- FastAPI
- Pydantic
- Python 3.11+
- uvicorn

## Contributing

Feel free to submit issues and enhancement requests!

## License

[MIT License](LICENSE)
